# Privacy Policy — ArchiTab

Effective date: December 2, 2026

## Overview

ArchiTab is a Chrome extension designed to provide a visual workspace for managing browser tabs, organizing browsing sessions, creating whiteboards, collaborating with other users and connecting a mobile device as a live camera.

ArchiTab includes the following features:

- Visual tab management.
- Tab grouping and split-view functionality.
- IdeaBoard personal and collaborative whiteboards.
- Paper Connect mobile camera streaming.

## Data Access and Usage

ArchiTab accesses the following information solely to provide its functionality:

- Open browser tab titles and URLs.
- Website favicons.
- Active tab status.
- Browser tab group names and colors.
- Recent tab identifiers.
- A temporary image of the visible active tab when the launcher is opened, used to create its blurred background.

Browser tab information is processed locally within the user's browser and is not transmitted to ArchiBridge.

The temporary background image is not permanently stored or transmitted by the launcher.

## Local Data Storage

ArchiTab may use local browser storage to retain:

- User preferences and appearance settings.
- Recent tab identifiers.
- Personal whiteboard drawings and embedded images.
- Application configuration and server preferences.

ArchiTab does not maintain a developer-operated browsing history database.

## IdeaBoard

IdeaBoard provides personal whiteboard and optional collaborative whiteboard functionality.

Personal whiteboard drawings and embedded images are processed locally within the user's browser.

When a user initiates or joins a collaborative session, ArchiBridge processes room identifiers, participant connection information and WebRTC signaling messages to establish connections between participants.

Whiteboard drawings, embedded images and pointer activity are exchanged directly between connected participants using WebRTC.

ArchiBridge is not designed to store collaborative whiteboard content.

Participants may receive and retain content shared during a collaborative session. Users should share invitation links only with trusted participants.

## Paper Connect

Paper Connect allows users to connect a compatible mobile device as a live camera.

The mobile browser requests camera access only when the user initiates camera functionality and grants the required browser permission.

ArchiBridge exchanges room identifiers and connection information required to establish a WebRTC connection between devices.

Camera streams are transmitted directly between connected devices using WebRTC. ArchiBridge is not designed to receive, record or store camera streams.

Users can stop camera sharing by ending the session or closing the relevant browser page.

## Cloud Infrastructure — ArchiBridge

ArchiTab uses ArchiBridge to support optional Paper Connect and IdeaBoard collaboration features.

ArchiBridge is hosted on Render and is accessible at:

https://archibridge.onrender.com

ArchiBridge provides:

- Guest-facing application pages.
- Temporary room management.
- Participant connection management.
- WebRTC signaling.

When users access ArchiBridge, the server and its hosting provider may process technical connection information, including IP addresses, HTTP request information, room identifiers and WebRTC signaling metadata.

Temporary room information is used to establish and manage collaboration sessions. Hosting providers may retain operational and security logs according to their own policies.

Render's privacy policy is available at:

https://render.com/privacy

## Peer-to-Peer Communication

Paper Connect and IdeaBoard collaboration use WebRTC peer-to-peer communication.

WebRTC connection establishment may expose network connection information, including IP addresses, to connected participants.

Users should establish connections and share room invitations only with people they trust.

## External Resources

ArchiTab uses Chrome's favicon functionality to display recognizable website icons.

Optional Excalidraw functionality may open external websites or request external resources when explicitly used.

External websites and services are subject to their respective privacy policies.

## Data Sharing

ArchiTab does not:

- Sell user data.
- Use user data for advertising.
- Share user data with data brokers.
- Use browsing activity for advertising or user profiling.

Information is exchanged with connected participants and infrastructure providers only as necessary to provide the requested functionality.

## Analytics and Tracking

ArchiTab does not include application-level analytics, advertising trackers or user profiling systems.

Infrastructure providers may maintain operational and security logs necessary to deliver their services.

## Permissions

ArchiTab requests the following Chrome permissions:

- **tabs:** Access and manage open browser tabs, including tab titles and URLs, for visual tab management, searching, switching and split-view functionality.
- **activeTab:** Access the visible active tab to generate the temporary blurred launcher background.
- **tabGroups:** Display, organize and filter browser tab groups.
- **storage:** Retain user preferences, recent tab identifiers, local application data and whiteboard content.
- **favicon:** Display website icons using Chrome's favicon functionality.
- **Host permission (https://archibridge.onrender.com/*):** Allows ArchiTab to communicate with the ArchiBridge backend for user-initiated IdeaBoard collaboration and Paper Connect sessions, including room management and connection signaling.

These permissions are used solely to support ArchiTab's functionality.

## Data Retention and Deletion

Locally stored information may remain in the user's browser until it is deleted through the application, cleared from browser storage or removed by uninstalling the extension.

ArchiBridge maintains temporary room information for collaboration and connection management.

Infrastructure logs may be retained according to the hosting provider's operational and security policies.

## Limited Use Disclosure

ArchiTab's use of information received from Chrome APIs adheres to the Chrome Web Store User Data Policy, including the Limited Use requirements.

## Changes to This Policy

This privacy policy may be updated to reflect future changes to ArchiTab, its features or supporting infrastructure.

## Contact

For privacy-related questions or concerns, please contact:

[mail4bharane@gmail.com](mailto:mail4bharane@gmail.com)