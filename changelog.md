# ClearDark+

## Changelog

### Version 3.0.1 (12/14/2026)

#### **Legacy Support Notice:** Versions of the theme lower than **version 3.0.1** are no longer supported. A warning banner will appear if your theme is out of date. Please download the latest `.theme.css` file to keep everything working.

* **New CSS Directory:** The core theme files are now loaded from a dedicated `css/v3/` endpoint to cleanly separate major versions.

* **Backward Compatibility:** Legacy files remain functional on the old v2.4.x branch without receiving v3 updates or features.

-----------------------------------------------------------------------------------------------------------

### Version 3.0.0 (12/09/2026)

#### **Legacy Support Notice:** Versions of the theme lower than **version 3.0.0** are no longer supported. A warning banner will appear if your theme is out of date. Please download the latest `.theme.css` file to keep everything working.

* **Frost:** A new frosted glass design — blur and saturation behind the surface, light reflections on the edges and a soft shadow — on popouts, context menus and submenus, modals, the settings window, the chat input, the hover toolbar, the "unsaved changes" bar, the colour picker, the profile widgets and the "Find or start a conversation" button. It is the theme's base design: nothing to set up. Users who want to can still fine-tune it from the new **FROST** section of the `.theme.css` file.

* **Message cards that fit their content:** Message cards now follow the size of the text, the username and the time instead of always taking the full width. Two new behaviour settings:

    - `--message-width`: `fit-content` (default) or `auto` to go back to full width cards.

    - `--message-max-width`: maximum width of the cards (`100%` by default, e.g. `70%` or `800px` for wide screens).

* **Adaptive hover toolbar:** On short messages the toolbar (reactions, reply, forward…) sits next to the card; on long messages it sits on the card's top corner. It never hides the username anymore and never goes under the member list. Adjustable with `--message-toolbar-space`.

* **A new look:** New Kame House background and a matching accent palette:

    - Main color `#3b5cab`, hover color `#7d91c4`.

    - Mentions `#e1986e`, reply accent `#726086`.

* **Date separators:** The date now sits in a small frosted card between the two lines.

* **Profiles:** Frosted profile widgets (Favorite Game, Games I Like, Want to Play…), light reflections on the user popout, and frosted popouts for profiles that use a Discord profile (without custom frame).

* **Quests:** Quest tiles now use a gradient of the accent colours instead of Discord's grey.

* **Calls:** The hang up and "stop watching" buttons use the danger colour, and only the hovered part changes colour.

* **Discord-related fixes:** Fixed several problems caused by recent Discord updates:

    - Avatar decorations and avatars of replies were misplaced.

    - The hover timestamp of grouped messages was misplaced.

    - The "jump to message" highlight stayed blue after clicking a reply.

    - The image viewer showed a large frame around the picture.

    - The hang up button lost its colour.

* **Backend:**

    - **Updated class map:** Synced the classes map with Discord's latest class names and added the missing ones.

    - **Frost mixins:** New `frost` and `frost-edge` mixins and a `_frost.scss` file, so any surface can be frosted with one line.

    - **Direct deployment:** The `builder.yml` workflow now builds the CSS and GitHub Pages itself, so the theme is live as soon as the build ends (no more one-update delay).

    - **Website:** Added a home page to the GitHub Pages site.

* **Fixed** various bugs.

-----------------------------------------------------------------------------------------------------------

### Version 2.4.0 (05/03/2026)

#### **Legacy Support Notice:** Versions of the theme lower than **version 2.4.0** are no longer supported. A warning banner will now appear if your theme is out of date. Please ensure you are using the latest version for continued compatibility.

* **Backend:**

    - **GitHub Actions Automation:** Enhanced the `builder.yml` workflow to automatically generate a unified `:root` inside the `_version.scss file`, ensuring seamless version tracking.

    - **SCSS Logic Optimization:** Transitioned from manual version strings to Sass interpolation `(#{$theme-version})` for more reliable and error-free builds.
 
    - **Multi-Version Tracking:** Implemented dual-variable tracking (`--latest-stable-version` and `--latest-stable-version-s`) to support both the Base ClearDark+ and Pokémon Collab versions of the theme simultaneously.

 * **Automated Alert Banner:** Added a top-bar notification that triggers automatically if a theme update is available, displaying both current and new version numbers. *(Updates to the `.theme.css` file will be rare, so you won't see this banner often.)*

 * **HSL Color Migration:** Converted some key UI colors to HSL format for better control over saturation and brightness.

 * **Variable Standardization:** Standardized all CSS variable comments to include descriptions, formats *(hex, rgb, hsl)*, and default values for easier user customization.

 * **Improved Maintenance:** The new centralized versioning system allows for instant theme-wide updates just by pushing a new version tag to GitHub.

 * **Fixed** various bugs related to color transparency and class naming.

-----------------------------------------------------------------------------------------------------------

### Version 2.3.2 (12/01/2026)

#### **Legacy Support Notice:** Versions of the theme lower than **version 2.3.2** are no longer supported. Please ensure you are using the latest version for continued compatibility.

* **Backend:**

    - **Code and File Restructuring:** Reorganized the project structure for better optimization and a clearer understanding of the modified containers.

    - **Version Control:** Moved the legacy version to a dedicated project branch to maintain a clean workspace.

    - **Class Clarity:** Improved class transparency by creating a dedicated folder for Discord variables and class tweaks.

    - **Structural Optimization:** Better file restructuring for more efficient handling of Discord’s internal structures.

    - **Documentation:** Added comprehensive comments to identify code targets, including guidelines on what can be customized or should remain untouched.

* **Faster loading of the theme:** Optimized the SCSS compilation and file delivery for a snappier user experience.

* **Some features are missing:** Note that some features are currently absent; these will be integrated into the backend code in future updates.

* **Fixed issues with class names:** Resolved conflicts and naming errors within the backend mapping.

* **Fixed theme unloading issue:** Addressed a bug where the theme would remain partially active after being disabled.

* **Multi-Output Deployment:** The compiler now generates both `main.css` and `betterdiscord.css` simultaneously for better modularity.

* **Easier Customization:** The new architecture makes it significantly easier to modify and adapt the theme to your preferences.

* **Fixed** various bugs.

-----------------------------------------------------------------------------------------------------------

### Version 2.0.2 (10/31/2025)

* **New Color Shade**: Added a darker shade of the `main color`, named `darker-main-color`, for enhanced design versatility.

* **Fixed** various bugs.

* Continued updating the back-end code.

-----------------------------------------------------------------------------------------------------------

### Version 2.0.1 (10/24/2025)

* **Bug Fixes:** Addressed various outstanding issues.

* **Discord-related fixes:** Fixed several problems caused by recent Discord updates that affected the theme's overall stability.

-----------------------------------------------------------------------------------------------------------

### v2.0.0 (10/03/2025)

### **This new version** represents a complete overhaul of the theme, focusing on performance, stability, and a better user experience.

* **A new theme version:** I've built the theme from the ground up for a fresher and more modern feel.

* **Enhanced performance:** The code has been fully optimized to provide a smoother and more satisfying browsing experience.

* **Improved features:** All previous features have been refined and improved.

* **Bug fixes:** I've resolved numerous issues from the previous version.

* **Greater customization:** The theme now offers more options for personalization.

* The theme now **works on all classic Discord themes** (Light, Ash, Dark, Onyx). It will automatically adapt its styling to match.

* **Discord-related fixes:** Fixed several problems caused by recent Discord updates that affected the theme's overall stability.

-----------------------------------------------------------------------------------------------------------

### v1.4.2 (08/03/2025)

* **Adjusted** the theme description for coherence.

* **Updated** the guide on the [GitHub project's](https://fo-lighty.github.io/ClearDark-Plus) main page.

-----------------------------------------------------------------------------------------------------------

### v1.4.1 (08/01/2025)

* **Fixed** an issue where the background wasn't displaying.

-----------------------------------------------------------------------------------------------------------

### v1.4.0 (08/01/2025)

* **Fixed** Discord conflict issues with the new version.

* Resolved incorrect text color display.

* **Improved** Discord's new HUD.

* Addressed plugin compatibility issues.

* **Enhanced** animation performance for transitions and rendering containers.

-----------------------------------------------------------------------------------------------------------

### v1.3.1 (05/05/2025)

* Fix a probleme with the reply halo using a wrong color.

* **Compatibility issue resolved** between the default and special themes within the theme folder.

* The code has been **improved to load faster**.

-----------------------------------------------------------------------------------------------------------

### v1.3.0 (04/30/2025)

* Old assets have been moved to a dedicated directory to facilitate the introduction of modern design, and potentially a theme refresh.

-----------------------------------------------------------------------------------------------------------

### v1.2.1 (04/14/2025)

* Fixed **hitbox problem** with the Discord **toolbar** (minimize, maximize, and close buttons).

* The code has been **improved to load faster** on startup.

-----------------------------------------------------------------------------------------------------------

### v1.1.0 (03/15/2025)
* **Lots of work** in the background refining the `source.css` file behind the scenes. You might not notice all the changes, but they're real for a smoother experience.

-----------------------------------------------------------------------------------------------------------

### v1.0.1 (01/31/2025)
* Fix the background that's no longer displaying correctly after 1 week.

-----------------------------------------------------------------------------------------------------------

### v1.0.0 (01/18/2025)
* Initial release.
