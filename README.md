## Quick Links

- [Overview](#overview)
- [Get Started](#get-started)
- [Source Navigation Overview](#source-navigation-overview)
- [Wiki](https://github.com/vadymvlm/STILBITE/wiki)

## Overview

Multiplayer 3D shooter for Windows with online infrastructure.

## Get Started

Before cloning the project, follow these steps:
1. Install Unity ([version](./STILBITE/ProjectSettings/ProjectVersion.txt)) with all required Build Support modules
   - Windows
   - Windows Dedicated Server

After cloning the project, follow these steps:
1. Clone and remove the `.origin` suffix from [ProjectSettings.asset.origin](./STILBITE/ProjectSettings/ProjectSettings.asset.origin) to create `ProjectSettings.asset`.
2. After making changes in the Project Settings, merge changes from `ProjectSettings.asset` into [ProjectSettings.asset.origin](./STILBITE/ProjectSettings/ProjectSettings.asset.origin), and set empty value for `organizationId` `cloudProjectId`.
3. Connect to the Cloud Project and select the Editor environment.

## Source Navigation Overview

