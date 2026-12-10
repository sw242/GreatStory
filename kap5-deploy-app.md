# Update app
## Git add and commit
git add deploy/retinento-backup.example.sh tests/test_deploy_backup_helper.py 
git commit -m 'Derive backup release metadata from active symlink' 
## Git tag
git tag -a test-candidate-20261207-5 -m 'Backup helper active release metadata fix' 
## Download archive to workstation
git archive --format=tar.gz --output=/tmp/retinento-test-candidate-20261207-5.tar.gz test-candidate-20261207-5 
sha256sum /tmp/retinento-test-candidate-20261207-5.tar.gz 
## Copy to test server
scp /tmp/retinento-test-candidate-20261207-5.tar.gz retinento-test:retinento-install/ 

## Create checksum and install
ssh retinento-test 'sha256sum "$HOME/retinento-install/retinento-test-candidate-20261207-5.tar.gz"; sudo -n /usr/local/sbin/retinento-install-release install --archive "$HOME/retinento-install/retinento-test-candidate-20261207-5.tar.gz" --release test-candidate-20261207-5'

## Deploy
ssh retinento-test 'sudo -n -l; sudo -n /usr/local/sbin/retinento-deploy-release --stage test --release test-candidate-20261209-2 --previous-release test-candidate-20261209-1'

## Test service manually
curl --fail https://retinento-test.fritz.box/health/ready



## Check env variables w/o printing the content
grep -q '^APP_ENV=.' /etc/retinento/test/retinento.env \
  && echo APP_ENV_configured \
  || echo APP_ENV_missing

[[ -n "${APP_ENV:-}" ]] \
  && echo APP_ENV_loaded \
  || echo APP_ENV_not_loaded