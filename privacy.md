# Privacy Policy — ArchiTab

Effective date: December 2, 2026

## Overview

ArchiTab is a Chrome extension designed to provide an integrated visual workspace for managing browser tabs, organizing browsing sessions, creating whiteboards, collaborating with other users and connecting mobile devices as live cameras.

ArchiTab provides the following features:

- macOS-inspired visual tab management.
- Browser tab searching, grouping and switching.
- Split-view functionality.
- IdeaBoard personal whiteboard with offline support.
- IdeaBoard multi-user whiteboard collaboration.
- Paper Connect mobile camera streaming.

## Data Access and Usage

ArchiTab accesses the following information solely to provide its functionality:

- Open browser tab titles and URLs.
- Website favicons.
- Active tab status.
- Browser tab group names and colors.
- Recent tab identifiers.
- A temporary image of the visible active tab when the launcher is opened, used to create its blurred background.

Browser tab titles, URLs and tab management information are processed locally within the user's browser and are not transmitted to ArchiBridge.

The temporary background image is not permanently stored or transmitted by the launcher.

ArchiTab does not maintain a developer-operated browsing history database.

## Local Data Storage

ArchiTab uses local browser storage to retain:

- Appearance and theme preferences.
- Launcher width preferences.
- Recent tab identifiers used for keyboard shortcuts.

IdeaBoard uses browser session storage to retain a reconnect token that supports reconnection to an existing collaborative session.

Drawings, embedded images, server preferences and other information saved by earlier versions of ArchiTab may remain in browser storage until removed.

## IdeaBoard — Personal Whiteboard

IdeaBoard includes a locally bundled Excalidraw whiteboard application.

The application and its required core executable components are distributed as part of the Chrome extension.

Personal whiteboard functionality is designed to operate locally without requiring an active internet connection or a connection to ArchiBridge.

Personal whiteboard drawings, embedded images and user interactions are processed locally within the user's browser.

ArchiTab does not transmit personal whiteboard content to ArchiBridge as part of normal personal whiteboard usage.

Certain optional features involving external resources may require an internet connection.

## IdeaBoard — Collaborative Whiteboard

IdeaBoard provides optional multi-user whiteboard collaboration.

When a user initiates or joins a collaborative session, ArchiBridge processes the information necessary to establish and manage connections between participants, including:

- Room identifiers.
- Participant identifiers and connection information.
- Session and reconnection tokens.
- WebRTC signaling messages.
- Network connection metadata.

Whiteboard drawings, embedded images and pointer activity are exchanged directly between connected participants using WebRTC data channels.

ArchiBridge handles room management and connection signaling. It does not relay or persist collaborative whiteboard content.

Guest participants may access a web-based version of IdeaBoard hosted by ArchiBridge.

Participants may receive, copy, export or retain content shared during a collaborative session.

Users should share room invitations and connection links only with trusted participants.

## Paper Connect — Mobile Camera Streaming

Paper Connect allows users to connect compatible mobile devices as live cameras.

The mobile browser requests camera access when the user initiates camera functionality. Camera access requires permission from the user through the browser.

ArchiBridge exchanges room identifiers and connection information necessary to establish a WebRTC connection between devices.

Camera streams are transmitted directly between connected devices using WebRTC.

ArchiBridge does not relay, record or store camera streams.

Users can stop camera sharing by stopping the camera session, revoking browser camera permissions or closing the relevant browser page.

Users should connect their cameras only to trusted devices and participants.

## Cloud Infrastructure — ArchiBridge

ArchiTab uses ArchiBridge to support optional IdeaBoard collaboration and Paper Connect functionality.

ArchiBridge is hosted on Render and is accessible at:

https://archibridge.onrender.com

ArchiBridge provides:

- Guest-facing application pages.
- Temporary room management.
- Participant connection management.
- WebRTC signaling.
- Session and reconnection management.

When users access ArchiBridge, the server and its hosting provider may process technical information, including:

- IP addresses.
- HTTP request information.
- Room identifiers.
- Participant identifiers.
- Session and reconnection tokens.
- WebRTC signaling metadata.
- Connection status information.

This information is processed to establish, maintain and manage the functionality requested by the user.

ArchiBridge does not receive browser tab titles, browsing history or browser tab URLs as part of ArchiTab's tab management functionality.

Render may maintain operational, access and security logs in accordance with its own policies.

Render's privacy policy is available at:

https://render.com/privacy

## Room Management and Data Retention

ArchiBridge maintains temporary room and connection information in server memory.

Room information is not stored in a persistent server-side database.

### IdeaBoard Room Retention

- A newly created room expires after 60 seconds if its host does not join.
- A room is removed when its host disconnects, subject to any supported reconnection handling.
- Session and connection information is maintained as required to support active collaboration.

### Paper Connect Room Retention

- A room is removed when both participants disconnect.
- A room may remain active while at least one participant remains connected.
- There is no fixed expiration period for a room while a participant remains connected.

Infrastructure-level logs may be retained separately according to the hosting provider's operational and security policies.

## Peer-to-Peer Communication

Paper Connect and IdeaBoard collaboration use WebRTC peer-to-peer communication.

WebRTC connection establishment may expose network connection information, including IP addresses, to connected participants.

The current implementation is designed primarily for connections between devices on the same local network.

ArchiBridge facilitates connection establishment and room management but does not act as a relay for camera streams or collaborative whiteboard content.

Users should establish connections and share room invitations only with people they trust.

## Website Favicons

ArchiTab primarily uses Chrome's favicon functionality to display recognizable website icons.

If an icon is unavailable through Chrome's favicon functionality, ArchiTab may attempt to retrieve the favicon directly from its website or another location hosting that favicon.

Such requests may expose standard network information, including the user's IP address, to the server hosting the favicon.

These requests are subject to the privacy policies of the respective external resource providers.

## Third-Party Components and External Resources

ArchiTab incorporates third-party software components, including Excalidraw and other libraries required to provide whiteboard and application functionality.

Core executable components required for the locally bundled IdeaBoard application are distributed with the Chrome extension.

Certain optional features may open external websites, load external resources or interact with third-party services.

Third-party components may contain optional functionality, including telemetry-related functionality, depending on their configuration.

External websites, services and resource providers are subject to their respective privacy policies.

## Analytics and Tracking

ArchiTab does not intentionally integrate application-level analytics, advertising trackers or user profiling systems.

Third-party software components may contain optional telemetry-related functionality depending on their configuration.

Infrastructure providers may maintain operational, access and security logs necessary to deliver and protect their services.

ArchiTab does not use browsing activity or collaborative content for advertising or user profiling.

## Data Sharing

ArchiTab does not:

- Sell or rent user data.
- Use user data for advertising.
- Share user data with data brokers.
- Use browsing activity for advertising or user profiling.
- Use personal whiteboard content or camera streams for advertising.

Information may be exchanged with connected participants, infrastructure providers and external resource providers as necessary to deliver the relevant functionality.

Information may also be disclosed when required by applicable law.

## Data Security

ArchiBridge uses HTTPS and secure WebSocket communication for production connection management and signaling.

WebRTC uses its built-in transport encryption mechanisms to protect camera streams and data channel communications between connected devices.

Users are responsible for sharing room invitations only with trusted participants and protecting access to their devices.

No internet-based communication system can guarantee absolute security.

## Chrome Extension Permissions

ArchiTab requests the following Chrome extension permissions.

### tabs

Allows ArchiTab to access and manage open browser tabs, including tab titles and URLs, for:

- Visual tab management.
- Tab searching and filtering.
- Switching between tabs.
- Closing tabs.
- Split-view functionality.

### activeTab

Allows ArchiTab to access the visible active tab when the user invokes the extension.

This permission is used to generate the temporary image required for the blurred launcher background.

### tabGroups

Allows ArchiTab to display, organize and filter browser tab groups, including group names and colors.

### storage

Allows ArchiTab to retain local application preferences, theme settings, launcher width preferences and recent tab identifiers.

### favicon

Allows ArchiTab to access Chrome's favicon functionality to display recognizable website icons in the visual tab launcher.

### Host Permission — ArchiBridge

ArchiTab requests access to the following specific host:

`https://archibridge.onrender.com/*`

This permission allows the locally bundled extension to communicate with the ArchiBridge backend for user-initiated IdeaBoard collaboration and Paper Connect functionality.

Communication may include:

- Room creation and management.
- Participant connection management.
- Session management.
- WebRTC connection signaling.

This permission is restricted to the ArchiBridge backend.

Personal IdeaBoard functionality does not require a connection to ArchiBridge.

ArchiTab does not use this host permission to transmit browser tab titles, browser tab URLs or browsing history to ArchiBridge.

All permissions are used to support the functionality described in this policy.

## User Controls and Data Deletion

Users may:

- Stop active collaboration and camera sessions.
- Close IdeaBoard or Paper Connect when they are no longer required.
- Revoke camera access through browser settings.
- Remove locally stored application information by clearing the relevant browser storage.
- Uninstall ArchiTab to remove extension-associated local data.

Session storage information is subject to the browser's session storage lifecycle.

Temporary server-side room information is removed according to the room lifecycle described in this policy.

Infrastructure logs may be retained according to the hosting provider's operational and security policies.

Content received, exported or retained by other participants during collaborative sessions is outside ArchiTab's direct control.

## Limited Use Disclosure

ArchiTab's use and transfer of information received from Chrome APIs adheres to the Chrome Web Store User Data Policy, including the Limited Use requirements.

Information obtained through Chrome APIs is used to provide or improve the user-facing functionality described in the Chrome Web Store listing and this privacy policy.

## Changes to This Policy

This privacy policy may be updated to reflect changes to ArchiTab, its features, third-party components or supporting infrastructure.

The effective date at the beginning of this policy indicates the date of the latest revision.

The latest privacy policy will remain publicly available at:

https://gomathitechnologies.github.io/mac-tab-launcher/privacy.html

## Contact

For privacy-related questions, concerns or requests, please contact:

[mail4bharane@gmail.com](mailto:mail4bharane@gmail.com)