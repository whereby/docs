---
description: >-
  Live Captions (or closed captions) provide AI-powered, real-time text
  representation of spoken content during events within a meeting room, such as
  presentations, meetings, or videos.
---

# Live Captions

## Summary

{% hint style="success" %}
Live Captions are currently in Open Beta.
{% endhint %}

{% hint style="info" %}
**Live Captions Billing**

Live Captions is a supplementary feature available on paid Whereby Embedded plans. Pricing depends on your Embedded plan type and the language selected.<br>

##### :mega: Upcoming pricing changes

**From 11 January 2027,** Live Captions billing will change from unmuted participant minutes to **spoken minutes.** The updated rates are listed below:<br>

##### Build (monthly) plan

| **Language**              | **Current rate (until 10 January 2027)** | **New rate (from 11 January 2027)** |
| ------------------------- | ---------------------------------------- | ----------------------------------- |
| **Primary languages\***   | $0.0065 per unmuted participant minute   | $0.008 per spoken minute            |
| **Secondary languages\*** | $0.024 per unmuted participant minute    | $0.012 per spoken minute            |

##### Enterprise (annual) plan

| **Language and usage**                          | **Current rate (until 10 January 2027)** | **New rate (from 11 January 2027)** |
| ----------------------------------------------- | ---------------------------------------- | ----------------------------------- |
| Primary languages (pre-purchased minutes)\*\*   | $0.0055 per unmuted participant minute   | $0.007 per spoken minute            |
| Primary languages (no pre-purchased minutes)    | $0.0065 per unmuted participant minute   | $0.008 per spoken minute            |
| Secondary languages (pre-purchased minutes)\*\* | $0.024 per unmuted participant minute    | $0.011 per spoken minute            |
| Secondary languages (no pre-purchased minutes)  | $0.024 per unmuted participant minute    | $0.012 per spoken minute            |

\* **Primary languages:** English, Spanish, Italian, French, Portuguese, and German. All other languages are currently considered secondary languages.

\*\* **Pre-purchased minutes:** To pre-purchase minutes on an Enterprise plan, please contact your CSM.
{% endhint %}

{% hint style="info" %}
**Current billing: Unmuted participant minutes**

_What is an unmuted participant minute?_ This is calculated using the number of participants who are unmuted during a call. For example, a 60 minute meeting containing 2 people who are unmuted for the whole meeting would use 120 unmuted participant minutes. From the moment someone is unmuted, this counts towards the number of unmuted participant minutes, even if they do not actively talk on the call.

**New billing: Spoken minutes (from 11 January 2027)**

_What is a spoken minute?_ This is calculated using the time in which participants are actually speaking. Silence, pauses, and participants who are unmuted but not talking do not count towards this calculation. You are only billed for when someone is speaking.
{% endhint %}

## How does it work?

Live Captions, or closed captions, automatically generate real-time text on the screen of a meeting room during the meeting itself. These open captions usually focus on key spoken content and may not include every single word, like filler words.

Primarily used for real-time accessibility, Live Captions help participants follow along as the meeting progresses without needing to listen to the audio.

## Setup <a href="#setup" id="setup"></a>

You can enable and configure Live Captions globally for your account, or individually for each room.

### Global configuration <a href="#global-configuration" id="global-configuration"></a>

When you enable Live Captions globally through the Dashboard, these settings become the default for all rooms and sessions. Enabling Live Captions globally will result in all meetings being captioned. You can override these global settings by specifying the caption on a per room basis.

If you want to use Live Captions for all of your meetings, you can enable it globally for your account. Go to “**Configure**” → “**Transcription**” section of your Dashboard and scroll down to the "**Live Captions**" section. Then, toggle the Live Captions feature on:

<figure><img src="../.gitbook/assets/image (21).png" alt=""><figcaption></figcaption></figure>

To disable Live Captions, you can use the same toggle to them toggle off. Now there will be no closed captioning in your meetings on a global level.

### Per room configuration <a href="#per-room-configuration" id="per-room-configuration"></a>

If you want to use Live Captions for some of your meetings, or if you need a different configuration for some of them, you can configure Live Captions individually for the room. Room parameters will override the global Live Captions settings.

{% hint style="warning" %}
The default language set on your organization’s dashboard can be overridden on a room level. This could result in the price charged for your use of live captions/session transcriptions being impacted. Please refer to the price for different languages at the top of the page for further details.
{% endhint %}

To do so, create the room with [POST /meetings](../reference/whereby-rest-api-reference/meetings.md#post-meetings) request and specify the live caption configuration. It's a sub-property of the `liveTranscription` object.

For example, if you want a meeting with just live captions, and not live transcriptions, you can specify the `liveCaptions` option in the `liveTranscription` property, but set the `startTrigger` to `none`.

```json
    "liveTranscription": {
        "startTrigger": "none",
        "liveCaptions": true
    }
```

## Additional Information

### Supported languages

Live Captions generate real-time speech to text in the specified language. You need to declare the language used by your session participants in advance - in the [global configuration](live-captions.md#global-configuration) or [per room](live-captions.md#per-room-configuration).

<details>

<summary>Live caption supported languages</summary>

* Catalan (ca)
* Chinese (Mandarin, Simplified) (zh)
* Chinese (Mandarin, Traditional) (zh-TW)
* Czech (cs)
* Danish (da)
* Dutch (nl)
* English (en)
* Finnish (fi)
* French (fr)
* German (de)
* German - Switzerland (de-CH)
* Greek (el)
* Hindi (hi)
* Indonesian (id)
* Italian (it)
* Japanese (ja)
* Korean (ko)
* Latvian (lv)
* Malay (ms)
* Norwegian (no)
* Polish (pl)
* Portuguese (pt)
* Brazilian Portuguese (pt-BR)
* Romanian (ro)
* Russian (ru)
* Slovak (sk)
* Spanish (es)
* Swedish (sv)
* Thai (th)
* Turkish (tr)
* Ukrainian (uk)
* Vietnamese (vi)

</details>

### HIPAA compliance

Live Captions is designed to protect ePHI (Electronic protected health information) and supports compliance with the HIPAA Security Rule.

## Known limitations

1. Currently, the language spoken cannot be auto-detected. For example, if the meeting is configured for English but French is spoken in the meeting, the language output will likely be incoherent. In this case, you will still be charged per unmuted participant minute for the configured language. After 11 Jan 2027, you will be charged per spoken minute for the configured language.
2. We don't show data related to Live Captions in the Insights Dashboard.
3. Live Captions are not available in the Whereby iOS app.
