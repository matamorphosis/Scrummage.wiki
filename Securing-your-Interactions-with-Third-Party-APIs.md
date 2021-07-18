# API Registration Security Considerations
When registering for an API to use in Scrummage please consider the following:
- Don't register for an API using a personal account or using a business account used to perform other operations, for example:
    * A social media account used by marketing to post content representing the organisation.
    * Your personal social media account used to keeping in touch with friends.
- Follow the principal of least privilege. Some API registrations have a series of roles that need to be requested to perform certain operations. Put simply, only obtain the necessary permissions needed by Scrummage to run searches.

# Storage of API Keys:
API keys are stored in a plaintext config.json file, which before your freak out, read the justification for this decision on the wiki page [The Long List of Tasks](https://github.com/matamorphosis/Scrummage/wiki/The-Long-List-of-Tasks) **"Note about Securing the "config.json" File"** section. However, considerations need to be taken to ensure that the system where Scrummage is running and these secrets are stored, is secured. While this isn't a full guide on system-hardening, please consider the following:
- The config.json file already has ownership restricted to the account used to install Scrummage and only the owner can read it. If you are using the docker image this account is root. Installing the application as root is advisable if done manually, but ensure root access is heavily restricted via something like a PAM solution.