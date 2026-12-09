git add deploy/retinento-backup.example.sh tests/test_deploy_backup_helper.py 
git commit -m 'Derive backup release metadata from active symlink' 
git tag -a test-candidate-20261207-5 -m 'Backup helper active release metadata fix' 
git archive --format=tar.gz --output=/tmp/retinento-test-candidate-20261207-5.tar.gz test-candidate-20261207-5 
sha256sum /tmp/retinento-test-candidate-20261207-5.tar.gz 
scp /tmp/retinento-test-candidate-20261207-5.tar.gz retinento-test:retinento-install/ 
ssh retinento-test 'sha256sum "$HOME/retinento-install/retinento-test-candidate-20261207-5.tar.gz"; sudo -n /usr/local/sbin/retinento-install-release install --archive "$HOME/retinento-install/retinento-test-candidate-20261207-5.tar.gz" --release test-candidate-20261207-5'

ssh retinento-test 'sudo -n -l; sudo -n /usr/local/sbin/retinento-deploy-release --stage test --release test-candidate-20261209-2 --previous-release test-candidate-20261209-1'