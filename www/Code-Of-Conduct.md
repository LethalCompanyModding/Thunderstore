---
title: Code of Conduct
parent: Home
nav_order: 4
---

# Lethal Company Modding: Community Code of Conduct

Our community is built on collaboration, respect, and a shared love for making Lethal Company even better. This Code of Conduct outlines our core values and the expectations we have for all community members and mod creators on Thunderstore.

## 1. Our Core Values

- **Cooperation over conflict:** We work together to build a better game and elevate each other's work.
- **Fair play:** We do not support client-side cheating mods or tools that grant unfair advantages without the game host's consent.
- **A welcoming space:** Hate, bigotry, and discrimination have no place here. We explicitly refuse to let our community be used as a platform to spread harmful content.

## 2. Content & Link Standards

We have zero tolerance for hate speech, discrimination or the promotion of violence against any identifiable group. This standard applies to everything you share:

- **Mod Content:** Your package titles, descriptions, and in-game content must be free of hateful material.
- **External Links:** Any spaces you link to—such as social media, Discord servers, or personal websites—must also be free of bigotry and properly moderated. Linking to extremist sites, hateful social media profiles, or unmoderated spaces that permit this behavior is a violation of our community standards.
- **Allowed Links:** You are always welcome to link to your GitHub repositories, Ko-fi, clean social media profiles, and moderated community hubs.

## 3. Modding & Upload Etiquette

To keep Thunderstore functional and safe for everyone, all uploaded packages must adhere to the following guidelines:

- **Do no harm:** Mod should generally not intentionally crash the game, corrupt save files, or damage a user's computer. Under most circumstances do not manipulate other mod's files or files outside of your plugin's or the game's specific directories. Examples:
  - A mod named `Crashes your game when you die` crashing the game when the player dies would generally be expected and allowed.
  - A mod called `Dave's Cool Plant Expansion` crashing the game if the user has a specific username or system locale would not be expected and removed for violating this rule.
- **Respect other creators:** In general, do not purposefully introduce incompatibilities or sabotage another author's work at runtime.
  - A mod named `DCPE Sound Fixer` that disables some functionality from the original `Dave's Cool Plant Expansion` while hooking into the new audio system of a game update to fix sound issues would be expected and acceptable.
  - A mod called `Wonderful Windmill Pack` that adds wonderful windmills but also unpatches Dave's Cool Plant Expansion because the author thinks Dave is jerk would not be expected nor permitted, even if disclosed in the readme under a section titled `Dave is a Jerk and I hate his mods`.
- **Be clear and honest:** Make sure your mod's name, icon, and description accurately reflect what it does. Do not misrepresent your package or re-upload existing mods under fake names to trick users.
- **Open libraries:** New mods intended to be used as libraries for other creators must use a permissive license to remain listed.

### 3-A. AI Content Disclosure

If your mod utilizes AI Generation for content in any capacity outside of the readme or thunderstore icon you must disclose this by selecting the `AI Generated` tag. Packages failing to do so may be removed at moderator discretion

### 3-B. Minimum Bar of Quality

Contributors to our community are expected to have a minimum understanding of how mods function. Mods that fail to meet this very low bar of quality will be removed at moderator discretion. Examples of items that may be considered when examining packages for quality:

- Using reflection to access members from assemblies always present in the domain that your mod already has first-class access to. This includes types from Assembly-Csharp, Harmony and BepInEx. These types are fully available without expensive and error-prone reflection via a publicizer.
- Using BaseUnityPlugin.Update, OnEnable or OnDisable. These methods do not function in Lethal Company due to the bootstrapper destroying BepInEx's manager.

## 4. Forking and Collaboration

While community fragmentation is sometimes a necessary part of modding, a new fork should always be treated as a last resort to avoid confusing users with multiple dependencies.

- **Try upstream first:** Attempt to solve issues by submitting a Pull Request to the original project.
- **Reach out:** If a mod is unmaintained, contact the original author to see if you can be added as a collaborator to the existing listing.
- **Community hosting:** If a fork is completely necessary and legally permitted, we highly encourage reaching out to staff (such as Robyn) to move the project into the Lethal Company Modding GitHub. This ensures the mod can be maintained indefinitely without breaking dependency strings in the future.

## 4-A. AI Content in "fixer" Mods

AI Generated "fix" type packages should not be submitted if the mod being fixed is any of the following:

- A mod with any significant amount of users regardless of type
- A mod of any type that is actively being maintained, especially if it has a way to report issues to the maintainers
- A library mod that other mods depend on regardless of maintained status

Persons submitting fixed versions of existing packages are expected to be knowledgeable and capable of maintaining the fixed package. AI Content is disqualifying on this front and should be avoided in most circumstances.
