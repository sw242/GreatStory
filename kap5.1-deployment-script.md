# Script retinento-test-release.sh
```
#!/usr/bin/env bash
#
# retinento-release.sh
#
# Erstellt einen Git-Tag, baut ein Archiv, kopiert es auf den Testserver,
# installiert den Release und deployt ihn.
#
# Aufruf:  ./retinento-release.sh [--yes] [--allow-dirty]
#   --yes          keine Rückfragen vor den Phasen (Eingaben für Tag, Message
#                  und previous-release werden weiterhin abgefragt)
#   --allow-dirty  nicht abbrechen, wenn der Git-Working-Tree Änderungen hat

set -euo pipefail

# ---------------------------------------------------------------------------
# Konfiguration
# ---------------------------------------------------------------------------
SSH_HOST="retinento-test"
REMOTE_DIR="retinento-install"                 # relativ zu $HOME auf dem Server
LOCAL_TMP="/tmp"
TAG_PREFIX="test-candidate"                    # Git-Tag und --release
ARCHIVE_PREFIX="retinento-test-candidate"      # Archivdatei
STAGE="test"
CURRENT_LINK="/opt/retinento/current"
INSTALL_CMD="/usr/local/sbin/retinento-install-release"
DEPLOY_CMD="/usr/local/sbin/retinento-deploy-release"

# ---------------------------------------------------------------------------
# Hilfsfunktionen
# ---------------------------------------------------------------------------
ASSUME_YES=0
ALLOW_DIRTY=0

die()  { echo "FEHLER: $*" >&2; exit 1; }
info() { echo; echo "==> $*"; }

confirm() {
    # confirm "Frage"  -> 0 bei Ja, 1 bei Nein
    [[ $ASSUME_YES -eq 1 ]] && return 0
    local answer
    read -r -p "$1 [j/N] " answer
    [[ "$answer" =~ ^([jJyY]|[jJ]a|[yY]es)$ ]]
}

ask_default() {
    # ask_default "Prompt" "Vorschlag"  -> Ergebnis auf stdout
    local prompt="$1" default="${2-}" value
    read -r -e -p "$prompt: " -i "$default" value
    printf '%s' "$value"
}

# ---------------------------------------------------------------------------
# Argumente
# ---------------------------------------------------------------------------
for arg in "$@"; do
    case "$arg" in
        --yes)         ASSUME_YES=1 ;;
        --allow-dirty) ALLOW_DIRTY=1 ;;
        -h|--help)     sed -n '2,12p' "$0"; exit 0 ;;
        *)             die "Unbekanntes Argument: $arg" ;;
    esac
done

# ---------------------------------------------------------------------------
# Voraussetzungen: Git-Repository, sauberer Working-Tree
# ---------------------------------------------------------------------------
git rev-parse --is-inside-work-tree >/dev/null 2>&1 \
    || die "Das Skript muss innerhalb eines Git-Repositories ausgeführt werden."
cd "$(git rev-parse --show-toplevel)"

if [[ $ALLOW_DIRTY -eq 0 && -n "$(git status --porcelain)" ]]; then
    die "Der Git-Working-Tree ist nicht sauber (--allow-dirty zum Ignorieren)."
fi

# ---------------------------------------------------------------------------
# Vorschlagswert für den Tag: höchste vorhandene Nummer heute + 1
# ---------------------------------------------------------------------------
today="$(date +%Y%m%d)"
max=0
shopt -s nullglob
for f in "$LOCAL_TMP/${ARCHIVE_PREFIX}-${today}-"*.tar.gz; do
    n="${f##*-}"          # z. B. 5.tar.gz
    n="${n%.tar.gz}"
    [[ "$n" =~ ^[0-9]+$ ]] && (( 10#$n > max )) && max=$((10#$n))
done
# vorhandene Git-Tags ebenfalls berücksichtigen, um Kollisionen zu vermeiden
while IFS= read -r t; do
    n="${t##*-}"
    [[ "$n" =~ ^[0-9]+$ ]] && (( 10#$n > max )) && max=$((10#$n))
done < <(git tag --list "${TAG_PREFIX}-${today}-*")
shopt -u nullglob

suggested_tag="${TAG_PREFIX}-${today}-$((max + 1))"

# ---------------------------------------------------------------------------
# Eingaben
# ---------------------------------------------------------------------------
TAG="$(ask_default 'Git-Tag / Release-Name' "$suggested_tag")"
[[ -n "$TAG" ]] || die "Tag darf nicht leer sein."
git check-ref-format "refs/tags/$TAG" || die "Ungültiger Tag-Name: $TAG"
git rev-parse -q --verify "refs/tags/$TAG" >/dev/null \
    && die "Der Tag $TAG existiert bereits."

# Archivname leitet sich aus dem Tag ab (test-candidate-... -> retinento-test-candidate-...)
ARCHIVE_NAME="retinento-${TAG}.tar.gz"
ARCHIVE_LOCAL="$LOCAL_TMP/$ARCHIVE_NAME"
[[ -e "$ARCHIVE_LOCAL" ]] && die "Archiv existiert bereits: $ARCHIVE_LOCAL"

TAG_MESSAGE=""
while [[ -z "$TAG_MESSAGE" ]]; do
    TAG_MESSAGE="$(ask_default 'Tag-Message (Pflichtfeld)' '')"
    [[ -n "$TAG_MESSAGE" ]] || echo "Die Message darf nicht leer sein."
done

# ---------------------------------------------------------------------------
# Phase 1: Tag, Archiv, Copy
# ---------------------------------------------------------------------------
info "Phase 1: Tag erstellen, Archiv bauen, auf $SSH_HOST kopieren"
echo "  Tag:     $TAG"
echo "  Message: $TAG_MESSAGE"
echo "  Archiv:  $ARCHIVE_LOCAL"
confirm "Phase 1 starten?" || die "Abbruch durch Benutzer."

git tag -a "$TAG" -m "$TAG_MESSAGE"
git archive --format=tar.gz --output="$ARCHIVE_LOCAL" "$TAG"
local_sha="$(sha256sum "$ARCHIVE_LOCAL" | awk '{print $1}')"
echo "  SHA256 lokal: $local_sha"

scp "$ARCHIVE_LOCAL" "${SSH_HOST}:${REMOTE_DIR}/"

# ---------------------------------------------------------------------------
# Phase 2: Checksumme prüfen und installieren
# ---------------------------------------------------------------------------
info "Phase 2: Checksumme prüfen und Release installieren"
remote_archive="\$HOME/${REMOTE_DIR}/${ARCHIVE_NAME}"
remote_sha="$(ssh "$SSH_HOST" "sha256sum \"$remote_archive\"" | awk '{print $1}')"
echo "  SHA256 remote: $remote_sha"

if [[ "$local_sha" != "$remote_sha" ]]; then
    die "Checksummen stimmen nicht überein. Abbruch vor dem Install."
fi
echo "  Checksummen stimmen überein."

confirm "Release $TAG auf $SSH_HOST installieren?" || die "Abbruch durch Benutzer."
ssh "$SSH_HOST" \
    "sudo -n $INSTALL_CMD install --archive \"$remote_archive\" --release \"$TAG\""

# ---------------------------------------------------------------------------
# Phase 3: Deploy
# ---------------------------------------------------------------------------
info "Phase 3: Deploy"
suggested_prev=""
if resolved="$(ssh "$SSH_HOST" "readlink -f \"$CURRENT_LINK\"" 2>/dev/null)" \
   && [[ -n "$resolved" && "$resolved" != "$CURRENT_LINK" ]]; then
    suggested_prev="$(basename "$resolved")"
else
    echo "  Hinweis: $CURRENT_LINK nicht auflösbar, bitte previous-release manuell eingeben."
fi

PREVIOUS=""
while [[ -z "$PREVIOUS" ]]; do
    PREVIOUS="$(ask_default 'Previous release' "$suggested_prev")"
    [[ -n "$PREVIOUS" ]] || echo "previous-release darf nicht leer sein."
done

echo "  Stage:            $STAGE"
echo "  Release:          $TAG"
echo "  Previous release: $PREVIOUS"
confirm "Deploy starten?" || die "Abbruch durch Benutzer."

ssh "$SSH_HOST" \
    "sudo -n -l; sudo -n $DEPLOY_CMD --stage $STAGE --release \"$TAG\" --previous-release \"$PREVIOUS\""

info "Fertig: $TAG wurde auf $SSH_HOST deployt."
```