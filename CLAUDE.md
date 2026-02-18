# CLAUDE.md — SmartThings Public Repository

This file provides guidance for AI assistants working with the SmartThingsPublic codebase.

## Repository Overview

This is the official SmartThings public GitHub repository containing community- and SmartThings-authored **SmartApps** and **Device Type Handlers (DTHs)**. All code runs on the SmartThings cloud platform and is written in the **SmartThings Groovy DSL** — a domain-specific language built on top of Apache Groovy 2.4.x.

The repository is primarily a library of Groovy source files; there is no traditional test suite and no runtime environment in this repo.

---

## Repository Structure

```
SmartThingsPublic/
├── smartapps/          # SmartApp source files (cloud-executed automation logic)
│   ├── smartthings/    # Official SmartThings SmartApps
│   ├── dianoga/        # Community-contributed SmartApps (by namespace/author)
│   ├── imbrianj/
│   └── <namespace>/    # Each contributor has their own namespace directory
│       └── <app-name>.src/
│           └── <app-name>.groovy
├── devicetypes/        # Device Type Handler (DTH) source files
│   ├── smartthings/    # Official SmartThings DTHs
│   ├── capabilities/   # Capability reference implementations
│   ├── fibargroup/     # Community-contributed DTHs (by namespace)
│   └── <namespace>/
│       └── <device-name>.src/
│           └── <device-name>.groovy
├── build.gradle        # Gradle build configuration
├── settings.gradle     # Gradle project settings
├── circle.yml          # CircleCI CI/CD configuration
├── gradlew / gradlew.bat
└── gradle/wrapper/
```

### Directory Naming Conventions

- Each SmartApp or Device Type lives in its own `<name>.src/` subdirectory.
- The `.groovy` file inside that directory **must have the same base name** as the directory (minus `.src`).
- Namespace directories correspond to the `namespace` field declared inside the Groovy file.
- Official SmartThings code uses the `smartthings` namespace.
- Community contributors use namespaces that are typically their GitHub username or reverse-domain identifier (e.g., `com-obycode`, `dianoga`, `fibargroup`).

---

## Code Architecture

### SmartApps

SmartApps are cloud-executed Groovy scripts that automate device behavior. Every SmartApp file follows this structure:

```groovy
/**
 * License header (Apache 2.0)
 */

// Optional: include localization or other modules
include 'localization'

// App metadata — required
definition(
    name: "App Name",
    namespace: "namespace",
    author: "Author Name",
    description: "What this app does.",
    category: "Category Name",
    iconUrl: "https://...",
    iconX2Url: "https://..."
)

// User-facing configuration UI
preferences {
    section("Section Title") {
        input "inputName", "capability.switchLevel", title: "Select a device"
        input "param", "number", title: "A number", required: false
    }
}

// Required lifecycle handlers
def installed() {
    log.debug "Installed with settings: ${settings}"
    initialize()
}

def updated() {
    log.debug "Updated with settings: ${settings}"
    unsubscribe()
    initialize()
}

def initialize() {
    subscribe(someDevice, "attributeName", handlerMethod)
}

// Event handlers
def handlerMethod(evt) {
    log.debug "Event: ${evt.name} = ${evt.value}"
    // automation logic
}
```

**Key SmartApp lifecycle methods:**
- `installed()` — called once when a user installs the app
- `updated()` — called when a user changes app settings
- `uninstalled()` — called when the app is removed

**Common SmartApp APIs:**
- `subscribe(device, attribute, handler)` — listen to device events
- `unsubscribe()` — remove all subscriptions
- `runIn(seconds, method)` — schedule a future method call
- `sendPush(message)` / `sendSms(phone, message)` — send notifications
- `setLocationMode(mode)` — change hub mode
- `log.debug/info/warn/error` — logging

### Device Type Handlers (DTHs)

DTHs define how the SmartThings platform communicates with a physical device over Z-Wave, ZigBee, LAN, or cloud-to-cloud (C2C). Every DTH file follows this structure:

```groovy
/**
 * License header (Apache 2.0)
 */

metadata {
    definition (name: "Device Name", namespace: "namespace", author: "Author") {
        capability "Switch"          // declare SmartThings capabilities
        capability "Refresh"
        capability "Configuration"

        // Protocol fingerprints for device identification
        fingerprint deviceId: "0x1001", inClusters: "0x25,0x26"   // Z-Wave
        fingerprint profileId: "0104", inClusters: "0000, 0006"    // ZigBee
    }

    simulator {
        // Define simulated messages for the IDE simulator
        status "on": "command: 2003, payload: FF"
        reply "2001FF": "command: 2003, payload: FF"
    }

    tiles(scale: 2) {
        multiAttributeTile(name:"switch", type: "lighting", width: 6, height: 4) {
            tileAttribute ("device.switch", key: "PRIMARY_CONTROL") {
                attributeState "on", label:'${name}', action:"switch.off", backgroundColor:"#79b821"
                attributeState "off", label:'${name}', action:"switch.on", backgroundColor:"#ffffff"
            }
        }
        standardTile("refresh", "device.refresh", decoration: "flat") {
            state "default", action:"refresh.refresh", icon:"st.secondary.refresh"
        }
        main "switch"
        details(["switch", "refresh"])
    }
}

// Parse incoming messages from device
def parse(String description) {
    // Convert raw description to SmartThings events
    def result = []
    def cmd = zwave.parse(description)  // Z-Wave
    // OR
    def event = zigbee.getEvent(description)  // ZigBee
    return result
}

// Capability command implementations
def on() { zigbee.on() }
def off() { zigbee.off() }
def refresh() { zigbee.onOffRefresh() }
def configure() { zigbee.onOffConfig() }
```

**Protocol-specific APIs:**
- Z-Wave: `zwave.parse()`, `zwave.basicV1.basicSet()`, `zwave.switchBinaryV1.switchBinaryGet()`, etc.
- ZigBee: `zigbee.on()`, `zigbee.off()`, `zigbee.getEvent()`, `zigbee.readAttribute()`, `zigbee.command()`
- `sendEvent(name: "switch", value: "on")` — publish device state events

### Capability Reference Implementations

The `devicetypes/capabilities/` directory contains minimal reference DTH implementations for each standard SmartThings capability (e.g., `Switch`, `Motion Sensor`, `Temperature Measurement`). These are not production device handlers — they exist solely to demonstrate the expected interface for each capability.

---

## Build System

The project uses **Gradle** with a custom SmartThings deployment plugin.

### Key Gradle Tasks

```bash
# Resolve and display dependencies
./gradlew dependencies \
  -PsmartThingsArtifactoryUserName="$ARTIFACTORY_USERNAME" \
  -PsmartThingsArtifactoryPassword="$ARTIFACTORY_PASSWORD"

# Compile both source sets (primary CI validation step)
./gradlew compileSmartappsGroovy compileDevicetypesGroovy \
  -PsmartThingsArtifactoryUserName="$ARTIFACTORY_USERNAME" \
  -PsmartThingsArtifactoryPassword="$ARTIFACTORY_PASSWORD"

# Deploy archives to S3
./gradlew deployArchives \
  -PsmartThingsArtifactoryUserName="$ARTIFACTORY_USERNAME" \
  -PsmartThingsArtifactoryPassword="$ARTIFACTORY_PASSWORD" \
  -Ps3Buckets="$S3_BUCKETS_DEV"

# Send Slack deployment notification
./gradlew slackSendMessage \
  -Pbranch="$CIRCLE_BRANCH" \
  -PslackToken="$SLACK_TOKEN" \
  -PslackWebhookUrl="$SLACK_WEBHOOK_URL" \
  -PslackChannel="$SLACK_CHANNEL"
```

### Gradle Source Sets

The build defines two Groovy source sets:
- `devicetypes` → compiles all `.groovy` files under `devicetypes/`
- `smartapps` → compiles all `.groovy` files under `smartapps/`

### Dependencies (from `build.gradle`)

| Dependency | Version | Used by |
|---|---|---|
| `groovy-all` | 2.4.7 | Both |
| `smartthings:appengine-z-wave` | 0.1.2 | devicetypes |
| `smartthings:appengine-zigbee` | 0.1.11 | devicetypes |
| `smartthings:appengine-common` | 0.1.8 | smartapps |
| `http-builder` | 0.7.1 | smartapps |
| `grails-web` | 2.3.11 | smartapps |
| `org.json:json` | 20140107 | smartapps |

Dependencies are pulled from SmartThings' private Artifactory instance (`artifactory.smartthings.com`) — they are **not publicly accessible**. The Gradle build will fail locally without valid Artifactory credentials.

---

## CI/CD Pipeline (CircleCI)

Defined in `circle.yml`. Uses **Oracle JDK 8**.

### Pipeline Stages

| Stage | Trigger | Action |
|---|---|---|
| Dependencies | Every push | `./gradlew dependencies` |
| Build (compile) | Every push | `./gradlew compileSmartappsGroovy compileDevicetypesGroovy` |
| Test | Every push | No tests (acknowledged: `"We don't have any tests :-("`) |
| Deploy → Dev | `master` branch | Deploy to dev S3 + Slack notify |
| Deploy → Staging | `staging` branch | Deploy to staging S3 + Slack notify |

**Note:** There is no automated test suite. Groovy compilation is the only CI validation.

### Deployment Branches

| Branch | Environment |
|---|---|
| `master` | Dev / development |
| `staging` | Staging |
| `production` | Production |

---

## Development Conventions

### File Organization

1. New SmartApps go in `smartapps/<your-namespace>/<app-name>.src/<app-name>.groovy`
2. New Device Types go in `devicetypes/<your-namespace>/<device-name>.src/<device-name>.groovy`
3. The namespace in the directory path **must match** the `namespace` field in the `definition()` or `metadata { definition() }` block.
4. The `.groovy` filename **must match** the parent directory name (minus `.src`).

### Groovy Code Style

- Use tabs for indentation (consistent with existing SmartThings files).
- SmartApps from SmartThings use 4-space-equivalent indentation via spaces; community files vary.
- Every file should begin with the Apache 2.0 license header block.
- Use `log.debug` liberally during development; avoid logging PII (user names, phone numbers, etc.).
- Prefer `log.debug` for trace-level output, `log.info` for significant events, `log.warn`/`log.error` for problems.

### License

All files in this repository are licensed under the **Apache License, Version 2.0**. Every new `.groovy` file should include the standard header:

```groovy
/**
 *  Copyright <YEAR> SmartThings (or your name)
 *
 *  Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except
 *  in compliance with the License. You may obtain a copy of the License at:
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
 *  Unless required by applicable law or agreed to in writing, software distributed under the License is
 *  distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 *  See the License for the specific language governing permissions and limitations under the License.
 */
```

### SmartApp Categories

Common valid category values seen in this codebase:
- `"Convenience"`, `"Safety & Security"`, `"Mode Magic"`, `"Energy Management"`
- `"Health & Wellness"`, `"Green Living"`, `"My Apps"`, `"SmartThings Labs"`

### Input Types for SmartApp `preferences`

Common input types:
- `"capability.<capabilityName>"` — device picker filtered by capability (e.g., `"capability.switch"`)
- `"device.deviceType"` — specific device type picker
- `"mode"` — SmartThings mode selector
- `"number"`, `"decimal"`, `"text"`, `"bool"`, `"enum"`, `"time"`, `"phone"`, `"contact"`

---

## Adding a New SmartApp

1. Create directory: `smartapps/<namespace>/<app-name>.src/`
2. Create file: `smartapps/<namespace>/<app-name>.src/<app-name>.groovy`
3. Add the license header, `definition()`, `preferences {}`, `installed()`, `updated()`, and event handlers.
4. Verify the namespace in `definition()` matches the directory namespace.
5. Run a compile check: `./gradlew compileSmartappsGroovy` (requires Artifactory credentials).
6. Test via the SmartThings IDE at [ide.smartthings.com](https://ide.smartthings.com).

## Adding a New Device Type Handler

1. Create directory: `devicetypes/<namespace>/<device-name>.src/`
2. Create file: `devicetypes/<namespace>/<device-name>.src/<device-name>.groovy`
3. Add the license header, `metadata { definition {} simulator {} tiles {} }`, `parse()`, and command methods.
4. Add fingerprints for automatic device matching (Z-Wave `deviceId`/`inClusters` or ZigBee `profileId`/`inClusters`).
5. Run a compile check: `./gradlew compileDevicetypesGroovy` (requires Artifactory credentials).
6. Test via the SmartThings IDE simulator.

---

## Important Notes for AI Assistants

- **No local execution**: SmartThings Groovy code cannot be run locally. Compilation via Gradle is the only local validation possible, and it requires private Artifactory credentials.
- **No test suite**: There are no unit or integration tests. The CI pipeline only compiles the code.
- **Platform APIs are implicit**: SmartThings-specific APIs (`subscribe`, `sendEvent`, `zwave`, `zigbee`, `atomicState`, etc.) are injected by the platform at runtime. They will not resolve in standard Groovy/IDE tooling.
- **Groovy version**: The platform targets Groovy 2.4.7. Avoid using Groovy 3.x+ syntax.
- **`atomicState` vs `state`**: Use `atomicState` for concurrent-access-safe state in Service Manager apps; use `state` for simpler cases.
- **SmartThings IDE**: The primary development tool is the web-based IDE at [ide.smartthings.com](https://ide.smartthings.com), where you can install, simulate, and debug SmartApps and DTHs.
- **Community contributions**: Files outside `smartthings/` namespaces are community-contributed and may vary significantly in code style and quality.
- **`physicalgraph` namespace**: The SmartThings platform runtime exposes classes under `physicalgraph.*` (e.g., `physicalgraph.zwave.Zwave`). This is the legacy platform namespace.

---

## Resources

- [SmartThings Developer Documentation](http://docs.smartthings.com)
- [GitHub Integration Guide](http://docs.smartthings.com/en/latest/tools-and-ide/github-integration.html)
- [SmartThings IDE & Simulator](http://ide.smartthings.com)
- [Community Forums](http://community.smartthings.com)
