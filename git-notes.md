## Setting Up Git on a Local Machine

1. Configure Your Identity

Set the name and email address that will be attached to your commits.
Global setup (applies to all repositories on your machine):

# git config --global user.name "Your Name"

# git config --global user.email "you@example.com"

Local setup (applies only to the current repository):

# git config user.name "Your Name"

# git config user.email "you@example.com"

## NOTE: If you use GitHub, use the same email address linked to your GitHub account (or your GitHub noreply email) so your commits are properly attributed to your profile.

2. Verify Your Configuration

Check your saved Git settings to make sure everything is accurate:

# git config --list

To check a specific setting individually:

# git config user.name

# git config user.email
