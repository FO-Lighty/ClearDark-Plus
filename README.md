# ClearDark+ v3
### **V3 is Here! The Frosted Translucent Dark Theme You've Been Waiting For!**

-------------------------------------------------------------------------

> [!IMPORTANT]
> ### Legacy Support Notice: Versions of the theme lower than version 3.0.0 are no longer supported. A warning banner will now appear if your theme is out of date. Please ensure you are using the latest version for continued compatibility.

-------------------------------------------------------------------------

## New version : ClearDark+ v3.0.0
Discord gets a sleek, frosted upgrade with ClearDark+ V3! Still clear, dark and full of life, now with frosted glass everywhere, message cards that fit their content and a brand new look.

* Check out the changelog : [Changelog v3.0.0](changelog.md)

### What's new in v3.0.0
- **Frost** — a frosted glass system (blur, light reflections on the edges, soft shadow) on popouts, context menus, modals, the settings window, the chat input, the hover toolbar, the date separators, the profile widgets and more. Everything can be tuned or turned off from the [Frost](#frost) variables.
- **Message cards that fit their content** — cards follow the size of the text, the username and the time instead of always taking the full width. Can be switched back to full width with [`--message-width`](#message-color-settings).
- **Adaptive hover toolbar** — on short messages the toolbar (reactions, reply, forward…) sits next to the card; on long messages it sits on the card's top corner, so it never hides the username or goes under the member list.
- **New background and colours** — Kame House background with a matching accent palette (blue and orange accent, softer reds).

#### **CSS link**

The updated source code ```main.css``` :

```
https://fo-lighty.github.io/ClearDark-Plus/css/main.css
```

<br/>

## Preview

Take a peek at these previews of the theme! These images will give you a glimpse into its unique style:

#### Main chat area

![preview_1](assets/preview/Main_Chat_Area.png)

#### User's friends

![preview 7](assets/preview/User's_Friends.png)

#### User server info

![preview_2](assets/preview/User_Info_Server.png)

#### User info popout

![preview_3](assets/preview/User_Info_Popout.png)

#### User settings

![preview_4](assets/preview/User_Settings.png)

#### DMs

![preview_5](assets/preview/DMs.png)

#### Cards

![preview_6](assets/preview/Cards.png)

<br/>

## About

I created this theme to share my knowledge and skills with everyone.<br/>
<br/>
Accessible, practical, and customizable are my guiding principles for this V3 of the project. A contrast adaptation has been made to meet the needs of some users (yes, I did this for you, those who use Discord's light theme).

### Credits
- Some layout ideas inspired by [Translucence](https://github.com/CapnKitten/Translucence) by CapnKitten in it early development.

### Installation
Installation of BetterDiscord :
- Download the installer on the official website (https://betterdiscord.app)
- Open the installer (*BetterDiscord.exe*)
- Follow the instruction and done!


Installing betterdiscord themes is really easy!
- Go into discord's settings
- Go to "*Themes*"
- Click on "*Open theme folder*"
- Move the ```.theme.css``` file you downloaded into the folder you just opened
- Click the checkbox in the top-right corner of the theme in discord to enable it

<br/>

## Variables

All the variables below are at the top of the ```.theme.css``` file. Change a value, save the file and Discord updates the theme right away.

> [!TIP]
> ### 🔧 Feature settings
> Most variables change a colour or a size. The ones marked with 🔧 change **how a feature behaves** (turn it on or off, switch a layout…). They stay in their own section below, here is a shortcut to them:
>
> | Variable | What it changes | Section |
> |---|---|---|
> | `--message-width` | `fit-content`: message cards follow their content / `auto`: full width cards | [Message Color Settings](#message-color-settings) |
> | `--message-max-width` | Maximum width of the message cards (`100%` = no limit, e.g. `70%` or `800px`) | [Message Color Settings](#message-color-settings) |

### Accent Colors
- `--main-color` - The **main accent color** (hex, rgb or hsl). Default: `#3b5cab`
- `--hover-color` - The **hover accent color** (hex, rgb or hsl). Default: `#7d91c4`
- `--success-color` - The **positive accent color** (hex, rgb or hsl). Default: `#43b581`
- `--danger-color` - The **danger accent color** (hex, rgb or hsl). Default: `#c55e6d`
- `--hsl-danger-color-hover` - The **danger accent color when hovered** (hang up, stop watching…) (hex, rgb or hsl). Default: `#67567a`
- `--accent-text-color` - The **accent text color** (hex, rgb or hsl). Default: `hsl(216,17%,94%)`
- `--darker-main-color` - The **darker main accent color** (hex, rgb or hsl). Default: `#060809`

### Status Colors
- `--online-color` - The **online status color** (hex, rgb or hsl). Default: `#43b581`
- `--idle-color` - The **idle status color** (hex, rgb or hsl). Default: `#faa61a`
- `--dnd-color` - The **Do Not Disturb status color** (hex, rgb or hsl). Default: `#982929`
- `--streaming-color` - The **streaming status color** (hex, rgb or hsl). Default: `#593695`
- `--offline-color` - The **offline/invisible status color** (hex, rgb or hsl). Default: `#808080`

### App Background
- `--background-shading-percent` - The **app background shading amount** (0 for complete smoothness). Default: `100%`
- `--background-image` - The **app background image** (link must be HTTPS). Default: `url(https://fo-lighty.github.io/ClearDark-Plus/assets/images/kame_house_dragon.jpg)`
- `--background-position` - The **app background position**. Default: `center`
- `--background-size` - The **app background size** (px). Default: `cover`
- `--background-attachment` - The **app background attachment**. Default: `fixed`
- `--background-filter` - The **app background adjustments** (ex: blur, saturation, brightness). Default: `saturate(calc(var(--saturation-factor, 1) * 1))`
- `--background-modifier-hover` - The **background modifier** for hover effects. Default: `hsl(0,0%,100%,0.075)`
- `--background-modifier-active` - The **background modifier** for active effects. Default: `hsl(0,0%,100%,0.1)`
- `--background-modifier-selected` - The **background modifier** for selected elements. Default: `hsl(0,0%,100%,0.125)`
- `--background-modifier-accent` - The **background modifier** for accent elements. Default: `hsl(0,0%,100%,0.175)`

### User Popout Background
- `--user-popout-image` - The **user popout background image** (link must be HTTPS) (not applied to nitro users). Default: `var(--background-image)`
- `--user-popout-position` - The **user popout position**. Default: `var(--background-position)`
- `--user-popout-size` - The **user popout size** (px). Default: `var(--background-size)`
- `--user-popout-attachment` - The **user popout background attachment**. Default: `var(--background-attachment)`
- `--user-popout-filter` - The **user popout background adjustments** (ex: blur, saturation, brightness). Default: `var(--background-filter)`

### Reply Color Settings
- `--reply-accent` - The **reply accent color** (hex, rgb or hsl). Also used for the end of the quest tiles gradient. Default: `#726086`

### Card Settings
- `--card-color` - The **background color of the cards**. Default: `hsl(0,0%,0%,0.4)`
- `--card-color-hover` - The **background color of the cards when hovered**. Default: `hsl(0,0%,0%,0.5)`
- `--card-color-select` - The **background color of the cards when selected**. Default: `hsl(0,0%,0%,0.625)`
- `--card-radius` - The **border radius of the cards**. Default: `10px`
- `--card-header-shadow` - The **box-shadow for the card header**. Default: `0px 3px 9px 0px hsl(0,0%,0%,0.25)`

### Frost
The frosted glass used on popouts, menus, modals, the settings window, the chat input and more.
- `--frost-blur` - The **blur behind the frost** (0px to turn the blur off). Default: `12px`
- `--frost-saturation` - The **colours seen through the frost** (100% = unchanged). Default: `140%`
- `--frost-brightness` - The **brightness seen through the frost** (below 1 = darker). Default: `1`
- `--frost-tint` - **How much of the main color tints the frost** (0% = theme shading only). Default: `0%`
- `--frost-reflex` - The **strength of the light reflections** on the frost edges (0 to turn them off). Default: `0.6`
- `--frost-light-color` - The **color of the reflections** (hex, rgb or hsl). Default: `hsl(0, 0%, 100%)`
- `--frost-light-angle` - **Where the light comes from**: `225deg` top-left, `270deg` top, `315deg` top-right. Default: `225deg`
- `--frost-radius` - The **corners** of popouts, menus and the chat input. Default: `12px`
- `--frost-radius-large` - The **corners** of modals and the settings window. Default: `16px`
- `--frost-backdrop-blur` - The **blur of the app behind an open modal** (0px to turn it off). Default: `4px`

### Mention Color Settings
- `--mention-color` - The **mention color**. Default: `#e1986e`
- `--mention-opacity` - The **opacity of the mention color**. Default: `1`

### Message Color Settings
- `--message-color` - The **background color of a message**. Default: `hsl(0,0%,0%,0.4)`
- `--message-color-hover` - The **background color of a message when hovered**. Default: `hsl(0,0%,0%,0.55)`
- `--message-radius` - The **border-radius of the messages**. Default: `10px`
- `--message-padding-top` - The **top padding of the messages**. Default: `8px`
- `--message-padding-side` - The **side padding of the messages**. Default: `8px`
- 🔧 `--message-width` - The **width of the message cards**: `fit-content` = the card follows the text, username and time / `auto` = full width. Default: `fit-content`
- 🔧 `--message-max-width` - The **maximum width of the message cards**, e.g. `70%` or `800px` (100% = no limit). Default: `100%`
- `--message-toolbar-space` - With `fit-content` cards: the **approximate width of the hover toolbar**. When there is less free room on the right of a card, the toolbar goes on its top corner. Default: `240px`

### User Modal Background
- `--user-modal-image` - The **user modal background image** (link must be HTTPS) (not applied to Nitro users). Default: `var(--background-image)`
- `--user-modal-position` - The **user modal position**. Default: `var(--background-position)`
- `--user-modal-size` - The **user modal size** (px). Default: `var(--background-size)`
- `--user-modal-attachment` - The **user modal background attachment**. Default: `var(--background-attachment)`
- `--user-modal-filter` - The **user modal background adjustments** (ex: blur, saturation, brightness). Default: `var(--background-filter)`

### Home Icon
- `--home-icon` - The **home button icon** (link must be HTTPS). Default: `url(https://fo-lighty.github.io/ClearDark-Plus/assets/icons/discord.svg)`
- `--home-size` - The **home button icon size** (px). Default: `cover`

### Fonts
- `--main-font` - The **main font** for the app (font must be installed). Default: `"gg sans", "Helvetica Neue", Helvetica, Arial, sans-serif`
- `--code-font` - The **font** for codeblocks (font must be installed). Default: `Consolas, "gg mono", "Liberation Mono", Menlo, Courier, monospace`

### Channel Colors
- `--channel-normal` - The **channel text color**. Default: `var(--interactive-text-default)`
- `--channel-muted` - The **muted channel text color**. Default: `var(--interactive-muted)`
- `--channel-hover` - The **hovered channel text color**. Default: `var(--interactive-text-hover)`
- `--channel-selected` - The **selected channel text color**. Default: `var(--interactive-text-active)`
- `--channel-selected-bg` - The **selected channel background**. Default: `var(--main-color)`
- `--channel-unread` - The **unread channel text color**. Default: `var(--main-color)`
- `--channel-unread-hover` - The **unread channel hover color**. Default: `var(--hover-color)`

### Accessibility
- `--focus-color` - The **outline** when pressing the TAB key. Default: `var(--main-color)`

### Theme Specific Shading
Each Discord theme (Light, Ash, Dark, Onyx) has its own shading block at the bottom of the ```.theme.css``` file, with these variables:
- `--background-shading` - The **app background shading color**.
- `--card-shading` - The **cards background shading color**.
- `--popout-shading` - The **popouts background shading color** (also the tint of the frost).
- `--modal-shading` - The **modals background shading color**.
- `--input-shading` - The **inputs background shading color** (also the tint of the frosted chat input).
- `--normal-text` - The **text color**.
- `--muted-text` - The **muted text color**.
