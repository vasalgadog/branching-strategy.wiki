# Branching strategy

## GitLab Flow

This strategy combines feature-driven development and branching with issue tracking. It works directly on the `main` branch for development. It's ideal for managing multiple environments, such as separate staging and productions. When the `main` branch is ready for deployment, it can be merged into the `production` branch and released. It's a good choice for products that require high quality and support continuous deployment and release, such as foundational platform products, and for medium-sized teams.

```mermaid
graph TD;
    subgraph MASTER
        A1(( )) --> A2(( ))
        A2 --> A3(( ))
        A3 --> A4(( ))
    end

    subgraph PRE-PRODUCTION
        B1(( )) --> B2(( ))
    end

    subgraph PRODUCTION
        C1(( ))
    end

    A2 -- DEPLOY --> B1
    A3 -- DEPLOY --> B2
    B1 -- DEPLOY --> C1

```

## Command `git cherry-pick`

This command allows you to apply a specific commit from one branch to another, instead of merging an entire branch.

i.e.

```
    > git cherry-pick <commit-hash>
```

