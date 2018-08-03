# Configuration Management Process

## Microservices configuration is based on a simple OSS based approach. There are 3 phases:

1.  Configuration staging: All the configurations should be staged in
    config repository created in CodeCloud. See [directory repository
    structure](Directory_Repository_Structure). This provides
    configuration files with same tooling that helps developers
    collaborate on code. Dev/Ops team members will be able to propose,
    review, suggest changes, etc.
2.  Config delivery: Pipeline created in Eco will use
    [Ansible](Ansible_API)for configuration delivery
    mechanism.
3.  Runtime-effective configuration: Localization will be done via
    standard Ansible precedence calculation mechanism (below).
    Kubernetes[Config Maps](Kubernetes_Config_Maps) and
    [secrets](K8S_Secrets)as the runtime mechanism for
    presenting configuration to applications
    1.  Ansible allows users to define variables at multiple levels.
        Generally used levels are :

        |              |             |
        |--------------|-------------|
        | Node/Cluster | host\_vars  |
        | Global       | group\_vars |
        | Namespace    | group\_vars |
        | Geoloc       | group\_vars |

## Best Practices** **

**Keep microservices configuration data small to maintain portability.**

**Encapsulate as much as possible into the container.**

**Configuration Data Should include:**

-   Environment specific configurations
-   Any other configurations that will change during the deployment

**Configuration Data Should NOT include:**

-   Static configurations (Configurations that never change)
-   Configurations that change per release.

****

**If an application or a service isnot following best practices and has
configuration data totaling more than 1 MB, it may follow different
pattern as described below:**

 Download configs on container startup

1.   Create a tar ball of the whole config directory. Put it in the
        internal AT&T repository based on Nexus.
    2.  Download using wget on container startup.
    3.  Make it available for the running container.
    4.  On container restart, check Persistence volume before
        downloading from Nexus to reduce external dependency on Nexus.
