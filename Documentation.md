# Documentation

## Requirements

- IntelliJ IDEA 2025.2 (build 252) or newer, Community or Ultimate.
- The Docker plugin is not needed.
- The Docker CLI (`docker compose`) is needed only for the Effective Config view.

## Open the diagram

1. Open a Compose file. These names are recognized: `compose.yaml`, `compose.yml`, `docker-compose.yml`, `docker-compose.yaml`, and override files such as `compose.override.yaml`.
2. The diagram opens beside the text in the same editor tab. Use the tab's view buttons to show the text only, the diagram only, or both.
3. A file with any other name is recognized when a `COMPOSE_FILE` in a `.env` file above it lists it.

## Read the Architecture canvas

- Each **service** is a card. Cards are ordered left to right by `depends_on`, not by their order in the file.
- Each card shows its healthcheck, restart policy, and mount status, so you do not need to open the file for them.
- **Networks, volumes, configs, and secrets** are summarized below the cards. A resource that no service uses is flagged.
- **Warnings** appear on the card they affect. See the table below.

## Validation warnings

Warnings describe what the file shows. They are free in every mode.

| Warning | What it means | How to fix |
|---|---|---|
| `depends_on` target not declared | A service depends on a name that is not a service in the project. | Declare the service, or correct the name. |
| Circular dependency | Services depend on each other in a loop, so Docker cannot order them. | Remove one dependency in the loop. |
| Port conflict | Two services publish the same host port, or overlapping ranges. | Change one host port. |
| Resource not used | A network, volume, config, or secret is declared but no service uses it. | Attach it to a service, or delete it. |
| Unrecognized `restart:` policy | The value is not `no`, `always`, `unless-stopped`, or `on-failure`. | Use one of those values. |
| Unknown volume mount mode | The mode after the last `:` in a volume is not a Docker mount option. | Use a valid mode such as `ro`, `rw`, or `z`. |
| `service_healthy` without a healthcheck | A dependency waits for `service_healthy`, but the target service defines no healthcheck in this file. An image can still supply one, so this states what the file shows. | Add a `healthcheck:`, or use another condition. |
| No `image` or `build` | A service has neither, so Docker cannot start it. A service that uses `extends` is not flagged. | Add an `image:` or a `build:`. |
| Expected a list or mapping | A field such as `ports` or `environment` has the wrong shape. | Rewrite the field in the shape the Compose file reference expects. |
| Source file does not exist | A config or secret points at a `file:` that is not on disk. | Create the file or correct the path. |
| `COMPOSE_FILE` could not be parsed | A `.env` value spans several quoted lines, which is not supported. | Put the value on one line. |

## Effective Config

Effective Config shows the merged result of a project's Compose files, resolved by `docker compose config`, so it matches what Docker runs. Turn it on with the mode toggle in the toolbar.

- **Files:** the base file, override files, and files pulled in with `include:`. Choose the base file and overrides in the toolbar.
- **Profiles:** pick which profiles to include. A profile set in `COMPOSE_PROFILES` in `.env` is selected for you.
- **Where a value comes from:** every resolved value - not just each service or resource - shows a chip naming the file that supplies it, with a note for what it replaced, down to each field of a nested value such as `deploy.resources.limits`.
- **`COMPOSE_FILE`:** a `COMPOSE_FILE` in a `.env` above the open file selects the files, so monorepos and non-standard names work.
- **Choices are remembered** per project and file once you make them.
- If `docker compose config` fails, the plugin shows the error and, where it can, the file and key that caused it.

## Edit (license required)

- **Edit dialog:** click a service to edit it in a tabbed form (General, Environment, Mounts, Connections, Runtime), covering image, environment, mounts, dependencies, networks, healthcheck, resource limits, and profiles. Changes are written into your existing YAML file, and comments and formatting are preserved. In Effective Config, each field shows a chip naming the file it saves to, and greyed rows for values another file already supplies.
- **Fallback editor:** fields the dialog does not cover are edited in a generic editor.
- **Add, attach, detach, and delete** services, networks, volumes, configs, and secrets from the canvas. Detaching a resource from one service does not affect other services. Deleting a resource removes it everywhere and asks first if it is still in use.
- **New file:** File > New creates a Compose file with a starter service.
- **Effective Config edits:** a change is written to the file that defines the value: the base file, an override, or an included file.
- **Checks before saving:** duplicate service names, invalid characters, and missing required fields are rejected.

## Licensing

Viewing the canvas, the warnings, and Effective Config is free. Editing requires a license, which is handled through JetBrains Marketplace. Use of the plugin is governed by the [End User License Agreement](EULA).

## Known limitations

- A second YAML document in a file is not shown in the This file view. Effective Config shows it.
- YAML `!reset` and `!override` tags are shown partially. Effective Config shows Docker's result.
- `extends` is not resolved in the This file view. Effective Config shows the inherited values.
- An `include:` path that contains `${VAR}` is skipped.
- An override file in a subfolder is not paired with a Compose file in a parent folder. Use `COMPOSE_FILE` in a `.env` instead.
- With several override files found by name, their order is not configurable.
- Renaming a service does not update `volumes_from`, `links`, or `network_mode` references in other files.
- Giving a service its first value for a field it has never had, while it exists only through `include:`, can produce a file some Docker Compose versions reject. Editing a field the service already has is not affected.

## Support and feedback

Report a bug or request a feature on the [issue tracker](https://github.com/devgrs1005/docker-compose-visualizer/issues), or email devgrs1005@gmail.com.
