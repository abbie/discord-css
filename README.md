## FAQ

**Q**: Will you continue supporting this / something similar for [one of the 100 Discord Phoenix plugin frameworks]?

**A**: Someone will probably tell a robot to do it before I care enough. If not, I'll tell a robot to do it and update this repository if I don't hate what the robot concocted. Otherwise, you can tell the robot to do it.

---

**Q**: Why is there no option to hide **Display Name Styles**?

**A**: You can disable them in Discord's settings: `Settings` > `Accessibility` > `Display Name Styles`

<img width="824" height="131" alt="image" src="https://github.com/user-attachments/assets/147c8925-e339-427e-aaeb-4c39bdf937b6" />



## Usage

Place the following into Vencord's QuickCSS:

```less
@import url('https://abbie.github.io/discord-css/import.css');

:root {
	/* --------------------------------------- */
	/* configure changes this stylesheet makes */
	/* set ones you don't want active to false */
	/* --------------------------------------- */

	--\\--compact-title-bar: true;
	--\\--compact-input-box: true;
	--\\--compact-context-menu: true;
	--\\--compact-user-area: true;
	--\\--compact-channel-categories: true;
	--\\--compact-server-list: true;

	--\\--hide-nameplates: true;
	--\\--hide-guild-tags: true;
	--\\--hide-profile-effects: true;
	--\\--hide-profile-frames: true;
	--\\--hide-avatar-decorations: false;
	--\\--hide-gradient-glow-usernames: true;
	--\\--hide-user-notes: false;
	--\\--hide-server-boost-goal: true;
	--\\--hide-server-activity: true;
	--\\--hide-user-activity: true;
	--\\--hide-quest-bar: true;
	--\\--hide-context-menu-quick-reactions: true;
	--\\--hide-hover-quick-reactions: false;
	--\\--hide-back-forward-buttons: true;
	--\\--hide-image-edit-button: true;
	--\\--hide-gif-button: false;
	--\\--hide-sticker-button: false;
	--\\--hide-emoji-button: false;
	--\\--hide-apps-button: true;
	--\\--hide-gift-button: true;
	--\\--hide-help-button: false;
	--\\--hide-inbox-button: false;
	--\\--hide-shop-button: false;
	--\\--hide-nitro-button: true;
	--\\--hide-quest-button: true;
	--\\--hide-active-now: true;
	--\\--hide-nitro-upsells: true;
	--\\--hide-vencord-desktop-platform-indicator: true;
	--\\--hide-cluttery-badges: false;
/* ^ hides quest, hypesquad, active dev, orb collector, last meadow online, and discriminator badges */

	--\\--darker-scrollbar: true;
	--\\--darker-hovered-message: true;
	--\\--prevent-sidebar-resizing: false;
	--\\--fix-minor-icon-misalignments: true;
}
```
