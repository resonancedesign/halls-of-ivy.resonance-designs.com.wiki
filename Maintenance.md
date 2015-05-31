# Maintenance

## Syncing [Moodle](https://github.com/moodle/moodle) Fork
### Configure Upstream Remote
1. From a Terminal/Bash/Command Prompt, navigate to the repository root
2. Verify that the remote repository configured for the fork

    `git remote -v`

    returns:

        origin  https://github.com/resonancedesign/halls-of-ivy.resonance-designs.com.git (fetch)`
        origin  https://github.com/resonancedesign/halls-of-ivy.resonance-designs.com.git (push)`
3. Add the remote upstream repository for the Moodle fork to the configuration

    `git remote add upstream https://github.com/moodle/moodle.git`
4. Using the command in step 2, verify that the remote repository configuration has the upstream. The prompt should return the following:

        origin  https://github.com/resonancedesign/halls-of-ivy.resonance-designs.com.git (fetch)`
        origin  https://github.com/resonancedesign/halls-of-ivy.resonance-designs.com.git (push)`
        upstream  https://github.com/moodle/moodle.git (fetch)`
        upstream  https://github.com/moodle/moodle.git (push)`

### Execute Sync
From a Terminal/Bash/Command Prompt, navigate to the repository root and execute these three commands:

    git fetch upstream
    git checkout master
    git merge upstream/master