# Types

### MediaStreamConstraints

{% embed url="https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia#constraints" %}

### MediaStream

{% embed url="https://developer.mozilla.org/en-US/docs/Web/API/MediaStream" %}

### MediaDeviceInfo

{% embed url="https://developer.mozilla.org/en-US/docs/Web/API/MediaDeviceInfo" %}

### DevicePermissionState: <mark style="color:green;">\<string></mark> <a href="#devicepermissionstate" id="devicepermissionstate"></a>

Whether the browser lets the page use a camera or a microphone. Import the type from `@whereby.com/browser-sdk/react`. See [Camera and microphone permission](uselocalmedia.md#camera-and-microphone-permission).

| Value       | Description                                                                                     |
| ----------- | ----------------------------------------------------------------------------------------------- |
| `"granted"` | Allowed                                                                                         |
| `"denied"`  | Refused                                                                                         |
| `"prompt"`  | Not known to be allowed or refused. The browser usually asks when media starts, but not always |

### RoomConnectionOptions: <mark style="color:green;">\<Object></mark> <a href="#roomconnectionoptions" id="roomconnectionoptions"></a>

| Property                                                                              | Description                                                                                                                                                                   |
| ------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `displayName?: string`                                                                | <p>The name to use for the local participant</p><p>(you) in the call</p>                                                                                                      |
| `localMediaConstraints?:` [`MediaStreamConstraints`](types.md#mediastreamconstraints) | Constraints to use for the local participant media (camera and microphone)                                                                                                    |
| `localMedia: LocalMedia`                                                              | Existing local media to use, as provided by the [`useLocalMedia`](uselocalmedia.md) hook                                                                                      |
| `roomKey?: string`                                                                    | Room key to use if the local participant should assume a non-standard role in the room, such as [host or viewer](../../whereby-product-features/user-roles-and-privileges.md) |

### ChatMessage: <mark style="color:green;">\<Object></mark> <a href="#chatmessage" id="chatmessage"></a>

<table><thead><tr><th>Property</th><th width="286.3333333333333">Type</th><th>Description</th></tr></thead><tbody><tr><td>id</td><td><code>string</code></td><td>Unique identifier for the chat message </td></tr><tr><td>senderId</td><td><code>string</code></td><td>Id of the participant who sent the chat message</td></tr><tr><td>parentId</td><td><code>string?</code></td><td>If present, indicates that the chat message is a reply to a chat message whose <code>id</code> matches the given <code>parentId</code> value here. If not present, then this chat message is not a reply to any other chat message(s) previously received</td></tr><tr><td>sig</td><td><code>string?</code></td><td>If the current participant is the owner of the chat message (i.e. they sent this chat message) then the service will return this property that can be used to e.g. remove this chat message at a later time (see <a href="../core-sdk-reference/api-reference/roomconnectionclient/#actions"><code>removeChatMessage</code> API)</a></td></tr><tr><td>text</td><td><code>string</code></td><td>Content of the chat message</td></tr><tr><td>timestamp</td><td><code>string</code></td><td>Timestamp of when the message was sent (TODO: format)</td></tr><tr><td>removed</td><td><code>boolean</code></td><td>If <code>true</code> then this chat message should be considered removed from any ongoing chat display</td></tr><tr><td>file</td><td><a href="useroomconnection/file-sharing.md#chatfileshare"><code>ChatFileShare</code></a><code>?</code></td><td>Present on chat messages that carry a shared file. Pass this to <code>downloadFile</code></td></tr><tr><td>broadcast</td><td><code>boolean?</code></td><td><code>true</code> if the host sent this chat message to every breakout group (see the <code>isBroadcast</code> parameter of <code>sendChatMessage</code>)</td></tr><tr><td>breakoutGroup</td><td><code>string?</code></td><td>Id of the breakout group the chat message was sent in. Not present for chat messages sent in the main room</td></tr><tr><td>mentions</td><td><a href="#chatmessagemention"><code>ChatMessageMention</code></a><code>[]?</code></td><td>Participants the chat message mentions. Not present when it mentions no one. See <a href="useroomconnection/#chat-mentions">Chat mentions</a></td></tr><tr><td>mentionsLocalParticipant</td><td><code>boolean</code></td><td><code>true</code> if one of the <code>mentions</code> has the local participant's <code>clientId</code></td></tr></tbody></table>

### ChatMessageMention: <mark style="color:green;">\<Object></mark> <a href="#chatmessagemention" id="chatmessagemention"></a>

A participant mentioned in a chat message. Write it in the chat message's `text` as `@displayName`. Import the type from `@whereby.com/browser-sdk/react`.

| Property    | Type     | Description |
| ----------- | -------- | ----------- |
| clientId    | `string` | Id of the mentioned participant (their `id`). It changes when the participant leaves and rejoins |
| displayName | `string` | Display name of the mentioned participant |

### LiveCaption: <mark style="color:green;">\<Object></mark>

<table><thead><tr><th width="234.69270833333331">Property</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td>resultId</td><td><code>string</code></td><td>Unique identifier for the current live caption result</td></tr><tr><td>participantId</td><td><code>string</code></td><td>Identifier of the participant</td></tr><tr><td>text</td><td><code>string</code></td><td>The text content of the live caption result (can be updated until the live caption is finalized)</td></tr><tr><td>timestamp</td><td><code>number</code></td><td>Timestamp of when the live caption was received</td></tr></tbody></table>

### CloudRecordingState: <mark style="color:green;">\<Object></mark> <a href="#cloudrecordingstate" id="cloudrecordingstate"></a>

<table><thead><tr><th>Property</th><th width="294.3333333333333">Type</th><th>Description</th></tr></thead><tbody><tr><td>status</td><td><code>"requested" | "recording" | "error"</code></td><td>Cloud recording status</td></tr><tr><td>startedAt</td><td><code>number</code></td><td>If <code>status</code> is <code>"recording"</code> then this field will show when the cloud recording started</td></tr><tr><td>error</td><td><code>string</code></td><td>If <code>status</code> is <code>"error"</code> then this field will show the error message received from the service</td></tr></tbody></table>

### LiveTranscriptionState: <mark style="color:green;">\<Object></mark> <a href="#localscreensharestatus" id="localscreensharestatus"></a>

<table><thead><tr><th>Property</th><th width="294.3333333333333">Type</th><th>Description</th></tr></thead><tbody><tr><td>status</td><td><code>null | "requested" | "transcribing" | "error"</code></td><td>Live transcription status</td></tr><tr><td>startedAt</td><td><code>number</code></td><td>If <code>status</code> is <code>"transcribing"</code> then this field will show when the live transcription started</td></tr><tr><td>error</td><td><code>string</code></td><td>If <code>status</code> is <code>"error"</code> then this field will show the error message received from the service</td></tr></tbody></table>

### LiveCaptionsState: <mark style="color:green;">\<Object></mark> <a href="#localscreensharestatus" id="localscreensharestatus"></a>

<table><thead><tr><th>Property</th><th width="294.3333333333333">Type</th><th>Description</th></tr></thead><tbody><tr><td>status</td><td><code>null | "requested" | "captioning" | "error"</code></td><td>Live captions status</td></tr><tr><td>startedAt</td><td><code>number</code></td><td>If <code>status</code> is <code>"captioning"</code> then this field will show when the live captions started for the local client</td></tr><tr><td>error</td><td><code>string</code></td><td>If <code>status</code> is <code>"error"</code> then this field will show the error message received from the service</td></tr><tr><td>captionLog</td><td><code>Array&#x3C;</code><a href="types.md#livecaption-less-than-object-greater-than"><code>LiveCaption</code></a><code>></code></td><td>Zero or more live captions data objects received from the Whereby Live Captions service. Entries in this array are removed after 5 seconds of inactivity since their last update.</td></tr></tbody></table>

### LocalScreenshareState: <mark style="color:green;">\<Object></mark> <a href="#localscreensharestatus" id="localscreensharestatus"></a>

<table><thead><tr><th width="220.73828125">Property</th><th>Description</th></tr></thead><tbody><tr><td><code>status: "requested" | "screensharing" | "error"</code></td><td>Local screen sharing status</td></tr><tr><td><code>startedAt?: string</code></td><td>If <code>status</code> is <code>"screensharing"</code> then this field will show when the local screen share started. Otherwise this field will be <code>undefined</code>.</td></tr><tr><td><code>error?: string</code></td><td>If <code>status</code> is <code>"error"</code> then this field will provide an error object received from the service. Otherwise this field will be <code>undefined</code>.</td></tr></tbody></table>

### LocalParticipant: <mark style="color:green;">\<Object></mark> <a href="#localparticipant" id="localparticipant"></a>

<table><thead><tr><th>Property</th><th width="294.3333333333333">Type</th><th>Description</th></tr></thead><tbody><tr><td>displayName</td><td><code>string</code></td><td>Display name of the local participant (you)</td></tr><tr><td>id</td><td><code>string</code></td><td>Local participant id</td></tr><tr><td>roleName</td><td><code>string</code></td><td>The role of the local participant. This will be one of the following values:<br><br><code>none</code>, <code>owner</code>, <code>member</code>, <code>visitor</code>, <code>granted_visitor</code>, <code>viewer</code>, <code>granted_viewer</code>, <code>host</code>, <code>recorder</code>, <code>streamer</code>, <code>captioner</code>, <code>assistant</code><br><br><code>owner</code> and <code>member</code> are participants logged in as the owner or a member of the room's organization</td></tr><tr><td>stream</td><td><a href="types.md#mediastream"><code>MediaStream</code></a><code>?</code></td><td><p>When set, the media stream (audio &#x26; video) of</p><p>the local participant</p></td></tr><tr><td>isAudioEnabled</td><td><code>boolean</code></td><td>The local participant has their microphone enabled</td></tr><tr><td>isVideoEnabled</td><td><code>boolean</code></td><td>The local participant has their camera enabled</td></tr><tr><td>isLocalParticipant</td><td><code>true</code></td><td>Always set to true. Can be used to easily identify the local participant if in an array with eg remote participants</td></tr><tr><td>breakoutGroup</td><td><code>string | null</code></td><td>Id of the breakout group the local participant is currently <em>in</em>. <code>null</code> or empty when they are in the main room</td></tr><tr><td>breakoutGroupAssigned</td><td><code>string</code></td><td>Id of the breakout group the local participant has been <em>assigned</em> to by a host. Empty string when unassigned. Compare with <code>breakoutGroup</code> to tell whether they still need to join</td></tr></tbody></table>

### RemoteParticipant: <mark style="color:green;">\<Object></mark> <a href="#remoteparticipant" id="remoteparticipant"></a>

<table><thead><tr><th>Property</th><th width="294.3333333333333">Types</th><th>Description</th></tr></thead><tbody><tr><td>displayName</td><td><code>string</code></td><td>Display name of the remote participant</td></tr><tr><td>id</td><td><code>string</code></td><td><p>Id of the remote</p><p>participant</p></td></tr><tr><td>roleName</td><td><code>string</code></td><td>The role of the local participant. This will be one of the following values:<br><br><code>none</code>, <code>owner</code>, <code>member</code>, <code>visitor</code>, <code>granted_visitor</code>, <code>viewer</code>, <code>granted_viewer</code>, <code>host</code>, <code>recorder</code>, <code>streamer</code>, <code>captioner</code>, <code>assistant</code><br><br><code>owner</code> and <code>member</code> are participants logged in as the owner or a member of the room's organization</td></tr><tr><td>stream</td><td><a href="types.md#mediastream"><code>MediaStream</code></a><code>?</code></td><td>Stream of the remote participant</td></tr><tr><td>isAudioEnabled</td><td><code>boolean</code></td><td>The remote participant has their camera enabled</td></tr><tr><td>isVideoEnabled</td><td><code>boolean</code></td><td>The remote participant has their microphone enabled</td></tr><tr><td>breakoutGroup</td><td><code>string | null</code></td><td>Id of the breakout group the participant is currently in. <code>null</code> or empty when they are in the main room</td></tr><tr><td>breakoutGroupAssigned</td><td><code>string</code></td><td>Id of the breakout group the participant has been assigned to. Empty string when unassigned, use it to render assignment state in a host's breakout panel</td></tr></tbody></table>

### ClientView: <mark style="color:green;">\<Object></mark> <a href="#clientview" id="clientview"></a>

A client view can be either a participant or a screenshare.

<table><thead><tr><th>Property</th><th width="294.3333333333333">Type</th><th>Description</th></tr></thead><tbody><tr><td>id</td><td><code>string</code></td><td>Client view id. The participant's id for their camera, <code>pres-&#x3C;participantId></code> for a remote participant's screenshare, and <code>local-screenshare</code> for your own screenshare. Pass it to <code>spotlightParticipant</code> and <code>removeSpotlight</code></td></tr><tr><td>clientId</td><td><code>string</code></td><td>Id of the participant</td></tr><tr><td>displayName</td><td><code>string</code></td><td>Display name of the participant or screenshare</td></tr><tr><td>stream</td><td><a href="types.md#mediastream"><code>MediaStream</code></a><code>?</code></td><td></td></tr><tr><td>isLocalClient</td><td><code>boolean</code></td><td>Is the client view owned by the local participant?</td></tr><tr><td>isAudioEnabled</td><td><code>boolean</code></td><td>The client view has their microphone enabled</td></tr><tr><td>isVideoEnabled</td><td><code>boolean</code></td><td>The client view has their camera enabled</td></tr><tr><td>isPresentation</td><td><code>boolean</code></td><td>The client view is a presentation (screenshare)</td></tr></tbody></table>

### Screenshare: <mark style="color:green;">\<Object></mark> <a href="#screenshare" id="screenshare"></a>

<table><thead><tr><th>Property</th><th width="294.3333333333333">Type</th><th>Description</th></tr></thead><tbody><tr><td>participantId</td><td><code>string</code></td><td>Id of the participant owning the screenshare</td></tr><tr><td>id</td><td><code>string</code></td><td>Id of the screenshare</td></tr><tr><td>hasAudioTrack</td><td><code>boolean</code></td><td></td></tr><tr><td>stream</td><td><a href="types.md#mediastream"><code>MediaStream</code></a><code>?</code></td><td></td></tr><tr><td>isLocal</td><td><code>boolean</code></td><td>Is the screenshare owned by the local participant?</td></tr></tbody></table>

### RoomConnectionStatus: <mark style="color:green;">\<string></mark> <a href="#roomconnectionstatus" id="roomconnectionstatus"></a>

<table><thead><tr><th width="222">Value</th><th>Description</th></tr></thead><tbody><tr><td><code>"ready"</code></td><td>Ready to join the room</td></tr><tr><td><code>"connecting"</code></td><td>Currently in the process of doing the initial connection in the room</td></tr><tr><td><code>"connected"</code></td><td>Connected in the room, this is the "stable" state</td></tr><tr><td><code>"room_locked"</code></td><td>Connection failed due to the room being locked, a knock is required to proceed</td></tr><tr><td><code>"knocking"</code></td><td>Waiting for the room host to respond to the knock request</td></tr><tr><td><code>"knock_on_hold"</code></td><td>The host put your knock request on hold. You are still in the waiting room and the host can accept or reject you later, so keep showing a waiting state rather than sending the participant away. Every message the host sends while you're on hold is added to <code>knockResponses</code>.<br><br>If the host included a message, it is available in <code>knockResponse</code>.</td></tr><tr><td><code>"knock_rejected"</code></td><td>The host rejected your knock request. If the host included a message, it is available in <code>knockResponse</code>.</td></tr><tr><td><code>"kicked"</code></td><td><p>The current participant was kicked from the room.</p><p>This can happen in the following scenarios:</p><ul><li>when a host, or another participant whose role allows it, ends the meeting for all participants in the room</li><li>when a host, or another participant whose role allows it, kicks the current participant individually from the room</li><li>when the server removes the current participant for another reason</li></ul><p><code>state.kickReason</code> says which. See <a href="#kickreason"><code>KickReason</code></a></p></td></tr><tr><td><code>"leaving"</code></td><td>The current participant has invoked the <code>leaveRoom</code> action to exit the room.</td></tr><tr><td><code>"left"</code></td><td>The current participant has now successfully left the room and all other room participants have been notified.</td></tr><tr><td><code>"disconnected"</code></td><td><p>The current participant has been disconnected from the room due to an unplanned loss of network connection.</p><p>This can happen during temporary network outage (e.g. loss of network or switching networks). If/when the network connection returns the SDK will change the room connection status to <code>reconnecting</code>automatically.</p></td></tr><tr><td><code>"reconnecting"</code></td><td><p>A lost internet connection has been re-established.</p><p>The SDK will now automatically re-connect the current participant to the previous room and the room connection state will change to either: a.) <code>knocking</code> if the room is locked, or; b.) <code>connected</code> if the room is unlocked.</p></td></tr></tbody></table>

### KickReason: <mark style="color:green;">\<string></mark> <a href="#kickreason" id="kickreason"></a>

Why you were removed from the room: `"kick" | "block" | "end-meeting" | "time-limit" | "concurrency-controls" | "agent-no-longer-in-use" | "quota-exhausted"`. `state.kickReason` is one of these values when `connectionStatus` is `"kicked"`. It's `null` until you're removed, and when the server sent no reason. Import the type from `@whereby.com/browser-sdk/react`. See [Why you were removed](useroomconnection/#why-you-were-removed).

| Value           | Description                                                                                       |
| --------------- | ------------------------------------------------------------------------------------------------- |
| `"end-meeting"` | Someone ended the meeting for everyone with `endMeeting()`                                        |
| `"kick"`        | Someone removed you with `kickParticipant()`                                                      |
| Other values    | Reasons the server sends for other removals, such as `"time-limit"` and `"concurrency-controls"` |

### JoinRoomStage: <mark style="color:green;">\<string></mark> <a href="#joinroomstage" id="joinroomstage"></a>

The step `joinRoom()` is waiting on. `state.joinStage` is one of these values, or `null` when no join is in progress. A join goes through the stages in this order.

<table><thead><tr><th width="222">Value</th><th>Description</th></tr></thead><tbody><tr><td><code>"credentials"</code></td><td>Getting device credentials. A request that fails is retried every 2 seconds</td></tr><tr><td><code>"organization"</code></td><td>Fetching the organization the room belongs to</td></tr><tr><td><code>"local_media"</code></td><td>Starting the camera and microphone. The join waits here while the browser asks for permission</td></tr><tr><td><code>"signal_connect"</code></td><td>Connecting to Whereby's signal server</td></tr><tr><td><code>"identify_device"</code></td><td>Waiting for the signal server to identify the device</td></tr><tr><td><code>"join_room"</code></td><td>Asked to join the room, waiting for the server to reply</td></tr></tbody></table>

### JoinRoomErrorNames: <mark style="color:green;">\<string></mark> <a href="#joinroomerrornames" id="joinroomerrornames"></a>

The errors `joinRoom()` rejects with when the SDK gives up on the join itself: `"organization_fetch_failed" | "join_cancelled"`.

<table><thead><tr><th width="222">Value</th><th>Description</th></tr></thead><tbody><tr><td><code>"organization_fetch_failed"</code></td><td>The organization the room belongs to couldn't be fetched</td></tr><tr><td><code>"join_cancelled"</code></td><td>The room was left (<code>leaveRoom()</code>, unmounting, or being kicked), or <code>joinRoom()</code> was called again, before the join finished</td></tr></tbody></table>

`joinRoom()` also rejects with the errors the server sends when it refuses the join, such as `"room_full"` or `"room_join_permission_denied"`. Those aren't part of this type.

### LiveStreamState: <mark style="color:green;">\<Object></mark> <a href="#livestreamstate" id="livestreamstate"></a>

<table><thead><tr><th>Property</th><th width="294.3333333333333">Type</th><th>Description</th></tr></thead><tbody><tr><td>status</td><td><code>"streaming"</code></td><td>Live streaming is in progress</td></tr><tr><td>startedAt</td><td><code>number</code></td><td>When the live stream started</td></tr></tbody></table>

### WaitingParticipant: <mark style="color:green;">\<Object></mark> <a href="#waitingparticipant" id="waitingparticipant"></a>

<table><thead><tr><th>Property</th><th width="294.3333333333333">Type</th><th>Description</th></tr></thead><tbody><tr><td>id</td><td><code>string</code></td><td>Id of the participant waiting to be let in</td></tr><tr><td>displayName</td><td><code>string</code></td><td></td></tr></tbody></table>

### WaitingParticipant on hold

A participant that a host has put on hold stays in the `waitingParticipants` list, they are still in the waiting room, just told to wait. The list entry itself is unchanged; the on-hold state lives on the waiting participant's own client, as the `knock_on_hold` connection status. Track locally which participants you put on hold if you want to reflect that in the host UI.

### KnockResponse: <mark style="color:green;">\<Object></mark>

The host's response to your knock, delivered when they put you on hold or reject you. Available as `state.knockResponse`. It is `null` until a response arrives, and a host who responds without writing anything produces a response with no `message` so always guard on `knockResponse?.message` rather than on `knockResponse` alone.

`state.knockResponses` lists every message the host sent during the current knock, oldest first, as `KnockResponse` objects. Two identical messages are two entries. Holds without a message and rejection messages aren't added. The list clears when the knock ends (let in, rejected or cancelled) and when the signal connection drops.

| Property | Type                   | Description                                                                                                                                      |
| -------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| message  | `string?`              | The message the host wrote when calling `holdWaitingParticipant` or `rejectWaitingParticipant`. Absent when the host responded without a message |
| sender   | `KnockResponseSender?` | Who the message came from. Populated with the host's display name for on-hold responses; rejections are delivered without sender details         |

### KnockResponseSender: <mark style="color:green;">\<Object></mark> <a href="#breakout" id="breakout"></a>

| Property    | Type              | Description                                      |
| ----------- | ----------------- | ------------------------------------------------ |
| displayName | `string \| null?` | Display name of the host who responded           |
| avatarUrl   | `string \| null?` | Avatar of the host who responded, when available |

### Breakout: <mark style="color:green;">\<Object></mark> <a href="#breakout" id="breakout"></a>

The full breakout state of the room, as `state.breakout`. Timestamp fields are epoch milliseconds unless noted, so they can be compared directly against `Date.now()` to drive countdowns.

| Property                   | Type                                                                       | Description                                                                                                                                                                                                            |
| -------------------------- | -------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| isAvailable                | `boolean`                                                                  | Breakout groups require a group (SFU) room. `false` in peer-to-peer rooms, where breakout actions are refused                                                                                                          |
| error                      | `string \| null`                                                           | Set when a breakout action was refused, for example starting a session in a peer-to-peer room                                                                                                                          |
| isActive                   | `boolean`                                                                  | The state of the breakout session. If it's true, a breakout session is currently ongoing in the room                                                                                                                   |
| currentGroup               | `{ id: string, name: string } \| null`                                     | The breakout group that the local participant is currently in. `null` if they are not in a group                                                                                                                       |
| groups                     | `{ [groupId: string]: string } \| null`                                    | The configured groups, as a map of group id to group name                                                                                                                                                              |
| enforceAssignment          | `boolean`                                                                  | When `true`, participants are meant to stay in the group they are assigned to. The SDK surfaces the flag but does not block `joinBreakoutGroup`, honour it in your UI, for example by only offering the assigned group |
| autoMoveToGroup            | `boolean`                                                                  | When `true`, assigned participants are moved into their group automatically when the session starts                                                                                                                    |
| moveToGroupGracePeriod     | `number \| null`                                                           | Seconds between the session starting and the automatic move into the group. Gives you a window to show a countdown and a "join now" button. Defaults to 10 when `autoMoveToGroup` is enabled                           |
| autoMoveToMain             | `boolean`                                                                  | When `true`, participants are moved back to the main room automatically when the session ends                                                                                                                          |
| moveToMainGracePeriod      | `number \| null`                                                           | Seconds between the session ending and the automatic move back to the main room. Defaults to 30 when `autoMoveToMain` is enabled                                                                                       |
| breakoutTimerSetting       | `boolean`                                                                  | Whether the session runs on a timer                                                                                                                                                                                    |
| breakoutTimerDuration      | `number`                                                                   | Length of the timer in seconds. Defaults to 1800 (30 minutes) when the timer is enabled without a duration                                                                                                             |
| startedAt                  | `Date \| null`                                                             | When the breakout session was started                                                                                                                                                                                  |
| endTime                    | `number \| null`                                                           | When the timer runs out, as a timestamp. Use it to render the remaining time                                                                                                                                           |
| moveToGroupAt              | `number \| null`                                                           | Timestamp of the upcoming automatic move into the group, or `null` when `autoMoveToGroup` is off                                                                                                                       |
| moveToMainAt               | `number \| null`                                                           | Timestamp of the upcoming automatic move back to the main room, or `null` when `autoMoveToMain` is off                                                                                                                 |
| groupedParticipants        | `{ clients: ClientView[], group: { id: string, name: string } \| null }[]` | List of the groups in the current breakout session, including the participants in each group                                                                                                                           |
| participantsInCurrentGroup | `ClientView[]`                                                             | Participants in the local participant's current group. Empty list when they are not in a group                                                                                                                         |
| broadcastingParticipants   | `ClientView[]`                                                             | Main-room participants currently being broadcast into every group. Only populated for participants who are inside a group                                                                                              |

### BreakoutSessionSettings: <mark style="color:green;">\<Object></mark>

The settings shared by `startBreakoutSession` and `updateBreakoutSession`. All fields are optional, anything you leave out keeps its current value.

| Property               | Type              | Description                                                                                                                                               |
| ---------------------- | ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| enforceAssignment      | `boolean?`        | Signal that participants should stay in their assigned group instead of picking one. Surfaced as `state.breakout.enforceAssignment` for your UI to honour |
| autoMoveToGroup        | `boolean?`        | Move assigned participants into their group automatically when the session starts                                                                         |
| moveToGroupGracePeriod | `number \| null?` | Seconds to wait before that automatic move. Defaults to 10 if you enable `autoMoveToGroup` without setting it                                             |
| autoMoveToMain         | `boolean?`        | Move participants back to the main room automatically when the session ends                                                                               |
| moveToMainGracePeriod  | `number \| null?` | Seconds to wait before that automatic move. Defaults to 30 if you enable `autoMoveToMain` without setting it                                              |
| breakoutTimerSetting   | `boolean?`        | Run the session on a timer                                                                                                                                |
| breakoutTimerDuration  | `number?`         | Timer length in seconds. Defaults to 1800 (30 minutes) if you enable the timer without setting it                                                         |

## StartBreakoutSessionOptions: <mark style="color:green;">\<Object></mark>

`BreakoutSessionSettings`, plus:

| Property    | Type                              | Description                                                            |
| ----------- | --------------------------------- | ---------------------------------------------------------------------- |
| groups      | `{ [groupId: string]: string }`   | **Required.** The groups to create, as a map of group id to group name |
| assignments | `{ [clientId: string]: string }?` | Which participants go where, as a map of `clientId → groupId`          |

### BreakoutGroupAssignedEvent: <mark style="color:green;">\<Object></mark>

| Property  | Type     | Description                                           |
| --------- | -------- | ----------------------------------------------------- |
| group     | `string` | Id of the group the local participant was assigned to |
| groupName | `string` | Name of that group                                    |

### BreakoutTimerEvent: <mark style="color:green;">\<Object></mark>

Carries no props. The `message` on the NotificationEvent describes what happened, and the current timer state is available in `state.breakout`.

### ToggleAudioOnlyModeOptions: <mark style="color:green;">\<Object></mark> <a href="#toggleaudioonlymodeoptions" id="toggleaudioonlymodeoptions"></a>

| Type                               | Description                                                                                                                         |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `autoDisableLocalCamera?: boolean` | Also turn off the local camera when enabling audio-only mode. The camera is not turned back on when audio-only mode is disabled |

### CallQualityLevel: <mark style="color:green;">\<string></mark> <a href="#callqualitylevel" id="callqualitylevel"></a>

`"ok" | "warning" | "critical"`

### RemoteParticipantQualityReport: <mark style="color:green;">\<Object></mark> <a href="#remoteparticipantqualityreport" id="remoteparticipantqualityreport"></a>

The call quality of each remote participant, keyed by `clientId`: `{ [clientId: string]: { quality: CallQualityLevel } }`. The local participant is not included. Empty (`{}`) until the first quality scores arrive after joining a room, and reset to empty after leaving.

| Type                                             | Description                                                                        |
| ------------------------------------------------ | ---------------------------------------------------------------------------------- |
| [`quality: CallQualityLevel`](#callqualitylevel) | The participant's overall call quality: the worse of their video and audio quality |

### CPUQualityLevel: <mark style="color:green;">\<string></mark> <a href="#cpuqualitylevel" id="cpuqualitylevel"></a>

`"ok" | "warning" | "critical"`

### LocalParticipantQualityReport: <mark style="color:green;">\<Object></mark> <a href="#localparticipantqualityreport" id="localparticipantqualityreport"></a>

The call quality of the local participant: `{ quality?: CallQualityLevel; cpu?: CPUQualityLevel }`. Empty (`{}`) until the first quality score arrives after joining a room, and reset to empty after leaving.

| Type                                               | Description                                                                                                                                                                                                                  |
| -------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`quality?: CallQualityLevel`](#callqualitylevel)  | The local participant's overall call quality: the worse of their video and audio quality                                                                                                                                    |
| [`cpu?: CPUQualityLevel`](#cpuqualitylevel)        | CPU pressure on the local device. Does not affect `quality`. Left out in browsers without the [Compute Pressure API](https://developer.mozilla.org/en-US/docs/Web/API/Compute_Pressure_API) (currently all but Chromium-based browsers) |

## Room integrations

Types for [room integrations](useroomconnection/room-integrations.md). All of them are exported from `@whereby.com/browser-sdk/react`. `RoomIntegrations` is the React name for core's `RoomIntegrationsState`.

### RoomIntegrations: <mark style="color:green;">\<Object></mark> <a href="#roomintegrations" id="roomintegrations"></a>

`state.roomIntegrations` on [`useRoomConnection`](useroomconnection/).

| Property   | Type                                                                  | Description |
| ---------- | --------------------------------------------------------------------- | ----------- |
| hasFetched | `boolean`                                                             | `true` once the room's list of integrations has loaded |
| isFetching | `boolean`                                                             | `true` while the list is loading |
| error      | [`RoomIntegrationErrorDetail`](types.md#roomintegrationerrordetail)` \| null` | The last error from a fetch, start, stop or props update |
| enabled    | [`RoomIntegration`](types.md#roomintegration)`[]`                     | Integrations switched on for the room, including ones the SDK can't run |
| embeddable | [`RoomIntegration`](types.md#roomintegration)`[]`                     | The subset of `enabled` that can run in an SDK app (YouTube and Miro) |
| running    | [`RoomIntegrationSessionView`](types.md#roomintegrationsessionview)`[]` | Sessions running in the main room or your current breakout group |

### RoomIntegration: <mark style="color:green;">\<Object></mark> <a href="#roomintegration" id="roomintegration"></a>

An integration the room offers, such as YouTube.

| Property          | Type                                | Description |
| ----------------- | ----------------------------------- | ----------- |
| roomIntegrationId | `string`                            | Id to pass to `startRoomIntegration` |
| name              | `string`                            | Machine name, for example `"youtube"` or `"miro"` |
| title             | `string`                            | Display name, for example `"YouTube"` |
| description       | `string`                            | Short description, for menus |
| type              | `string`                            | The integration's category, for example `"video"` |
| icons             | `{ small: string; large: string }`  | Icon URLs |
| link              | `{ href: string; text: string }`    | The provider's website |
| contentTagName    | `string`                            | Custom element name of the content, for example `"youtube-integration-contentframe"` |
| entrypoint        | `string`                            | URL of the integration's script. Used by the Whereby app, not by the SDK |
| webview           | `string`                            | URL of the page that shows running content. The picker is `bootstrap.html` next to it |
| matcher           | `RegExp`                            | Matches links this integration can show |
| isEmbeddable      | `boolean`                           | `true` if the integration can run in an SDK app |

### RoomIntegrationSession: <mark style="color:green;">\<Object></mark> <a href="#roomintegrationsession" id="roomintegrationsession"></a>

A running integration as the server describes it.

| Property                        | Type                                                | Description |
| ------------------------------- | --------------------------------------------------- | ----------- |
| roomIntegrationSessionId        | `string`                                            | Id of the running session. Pass it to `stopRoomIntegration` |
| roomIntegrationId               | `string`                                            | The integration that's running |
| breakoutGroupId                 | `string`                                            | The breakout group it runs in. `""` in the main room |
| tagName                         | `string`                                            | Custom element name of the content |
| shareUrl                        | `string`                                            | The `https` URL of the shared content |
| props                           | [`RoomIntegrationProps`](types.md#roomintegrationprops) | The content's current state, such as the video position |
| clientId                        | `string`                                            | Id of the participant who started it |
| roomIntegrationSessionStartedAt | `number \| null`                                    | When it started, in epoch milliseconds |

### RoomIntegrationSessionView: <mark style="color:green;">\<Object></mark> <a href="#roomintegrationsessionview" id="roomintegrationsessionview"></a>

The entries in `state.roomIntegrations.running`. A [`RoomIntegrationSession`](types.md#roomintegrationsession), plus:

| Property             | Type                                          | Description |
| -------------------- | --------------------------------------------- | ----------- |
| integration          | [`RoomIntegration`](types.md#roomintegration) | The integration that's running |
| isPresenter          | `boolean`                                     | `true` if you started it |
| presenterDisplayName | `string \| null`                              | Display name of the participant who started it. `null` if that's you, or if they've left |
| canStop              | `boolean`                                     | `true` if you can stop it: you started it, or your role is `owner`, `host` or `assistant` |

### RoomIntegrationProps: <mark style="color:green;">\<Object></mark> <a href="#roomintegrationprops" id="roomintegrationprops"></a>

```ts
type RoomIntegrationProps = { [key: string]: string | number | boolean | null };
```

A flat object of primitive values. Each integration defines its own keys. YouTube uses keys such as `videoref`, `seek`, `paused` and `aspectratio`.

### RoomIntegrationErrorDetail: <mark style="color:green;">\<Object></mark> <a href="#roomintegrationerrordetail" id="roomintegrationerrordetail"></a>

| Property | Type                                                  | Description |
| -------- | ----------------------------------------------------- | ----------- |
| code     | [`RoomIntegrationError`](types.md#roomintegrationerror) | What went wrong. Switch on this |
| message  | `string`                                              | A description for developers |

### RoomIntegrationError: <mark style="color:green;">\<string></mark> <a href="#roomintegrationerror" id="roomintegrationerror"></a>

`"unknown_integration"`, `"integration_not_enabled"`, `"invalid_content"`, `"not_allowed_to_stop"`, `"not_in_a_room"`, `"forbidden"`, `"missing_parameters"`, `"invalid_parameters"`, `"internal_server_error"` or `"unknown"`. See [Errors](useroomconnection/room-integrations.md#errors) for what each one means.

### RoomIntegrationContent: <mark style="color:green;">\<Object></mark> <a href="#roomintegrationcontent" id="roomintegrationcontent"></a>

What `startRoomIntegration` needs besides the integration id. Returned by `roomIntegrationContent.youtube()` and `.miro()`.

| Property | Type                                                | Description |
| -------- | --------------------------------------------------- | ----------- |
| tagName  | `string`                                            | Custom element name of the content |
| shareUrl | `string`                                            | The `https` URL of the content |
| props    | [`RoomIntegrationProps`](types.md#roomintegrationprops) | The content's starting state |

`RoomIntegrationPickerResult`, the value `onPicked` receives, has the same shape.

### RoomIntegrationPickerOutcome: <mark style="color:green;">\<Object></mark> <a href="#roomintegrationpickeroutcome" id="roomintegrationpickeroutcome"></a>

What `subscribeToRoomIntegrationPicker` passes to `onOutcome`.

```ts
type RoomIntegrationPickerOutcome =
    | { type: "submitted"; content: RoomIntegrationPickerResult }
    | { type: "cancelled" }
    | { type: "error"; error: Error };
```

### RoomIntegrationIframeProps: <mark style="color:green;">\<Object></mark> <a href="#roomintegrationiframeprops" id="roomintegrationiframeprops"></a>

Returned as `iframeProps` by [`useRoomIntegrationPicker`](useroomintegrationpicker.md) and [`useRoomIntegrationView`](useroomintegrationview.md). Spread all of it onto your `<iframe>`.

| Property | Type                                           | Description |
| -------- | ---------------------------------------------- | ----------- |
| ref      | `React.RefObject<HTMLIFrameElement \| null>`   | Lets the hook check that messages come from this frame. Required |
| src      | `string`                                       | The page to load |
| title    | `string`                                       | Accessible name of the frame |
| allow    | `string`                                       | Permissions policy for the frame |

### CellView: <mark style="color:green;">\<Object></mark> <a href="#cellview" id="cellview"></a>

A cell in the grid layout, as returned by [`useGrid`](videogrid.md#usegrid). Integration cells are only returned when `useGrid` is called with `includeIntegrations: true`. Either a `VideoCellView` or an `IntegrationCellView`, told apart by `type`.

| Property     | Type                                      | Description |
| ------------ | ----------------------------------------- | ----------- |
| type         | `"video" \| "integration"`                | What the cell shows |
| cellId       | `string`                                  | Stable id. The client view id (`client.id`) for video cells, so a screenshare and the sharer's camera have different ids. `"room-integration:<roomIntegrationSessionId>"` for integration cells. Use it as the React `key` |
| clientId     | `string`                                  | Same as `cellId` for integration cells |
| aspectRatio  | `number?`                                 | Width divided by height |
| isDraggable  | `boolean?`                                | Whether the cell can be dragged. `false` for integration cells |
| isSubgrid    | `boolean?`                                | `true` for cells in the subgrid |
| client       | [`ClientView`](types.md#clientview)`?`    | `VideoCellView` only. The participant or screenshare |
| session      | [`RoomIntegrationSessionView`](types.md#roomintegrationsessionview) | `IntegrationCellView` only. The running integration |

Video cells can also carry `avatarSize`, `cellPaddings` and `isPlaceholder`, used by the default layout.

## Events

### NotificationEvent

All events are of type `NotificationEvent`, with

| Property | Type                               | Description |
| -------- | ---------------------------------- | ----------- |
| type     | `string`                           |             |
| message  | `string`                           |             |
| props    | [EventProps](types.md#event-props) |             |

## Event Props

### StickyReactionEvent

| Property       | Type                                              | Description |
| -------------- | ------------------------------------------------- | ----------- |
| client         | [RemoteParticipant](types.md#remoteparticipant)   |             |
| stickyReaction | `{ reaction: string, timestamp: string } \| null` |             |

### RequestAudioEvent

| Property | Type                                            | Description |
| -------- | ----------------------------------------------- | ----------- |
| client   | [RemoteParticipant](types.md#remoteparticipant) |             |
| enable   | `boolean`                                       |             |

### RequestScreenshareEvent

| Property | Type                                            | Description |
| -------- | ----------------------------------------------- | ----------- |
| client   | [RemoteParticipant](types.md#remoteparticipant) |             |
| enable   | `boolean`                                       |             |

### SignalStatusEvent

| Property | Type | Description |
| -------- | ---- | ----------- |
|          |      |             |
|          |      |             |

### ChatMessageEvent

| Property    | Type                                            | Description |
| ----------- | ----------------------------------------------- | ----------- |
| client      | [RemoteParticipant](types.md#remoteparticipant) |             |
| chatMessage | [ChatMessage](types.md#chatmessage)             |             |
