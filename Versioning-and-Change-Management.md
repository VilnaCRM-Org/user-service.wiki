This document outlines the approach to versioning and change management for the User Service. We aim to maintain a clear, consistent, and predictable process for the development and release of new features, ensuring stability and reliability for our users and contributors.

## Versioning Policy

Unlike many projects that use semantic versioning, the User Service does not assign version numbers to its API. Instead, we follow a **Deprecation Policy** to manage changes and ensure backward compatibility.

### Deprecation Policy

Our deprecation policy is designed to give developers ample notice of breaking changes and deprecated features:

- **Announcement**: Deprecated features and impending removals are announced in the project's release notes and documentation at least one major release cycle in advance.
- **Transition Period**: After announcing a deprecation, we provide a minimum transition period of 6 months (or longer, depending on the impact) during which the deprecated feature remains available.
- **Removal**: Details about the removal of deprecated features, including the final date or version, are communicated through the project's official channels.

Learn more about [[Release Notes|Release-Notes]].