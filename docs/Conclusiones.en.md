# Conclusion

With this project, we have successfully configured secure remote access to Ubuntu servers by replacing traditional passwords with SSH keys.

## What have we achieved?

- **Enhanced security:** By disabling password authentication and using public and private keys, we block brute-force attacks and prevent credentials from being stolen over the network.
- **Fast and reliable keys:** We learned to use the **Ed25519** algorithm as it is the most modern and fastest option, leaving **RSA** only for legacy systems.
- **Well-protected files:** By applying proper permissions and a passphrase, we ensure that no one else on the machine can read or copy our private key.
- **Workflow convenience:** Thanks to the SSH agent, we only need to enter the passphrase once per session rather than on every connection.

## Future Improvements

Here are a series of proposals for future improvements to the project:

- **Periodic key rotation:** Change keys once a year and remove unused ones from the servers.
- **Block suspicious attempts:** Install tools to automatically block IP addresses attempting to attack the server.
- **Centralized access:** Use SSH certificates instead of manually copying keys to each server when the network has a large number of machines.