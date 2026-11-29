<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/yui-lockup-dark.svg">
    <img src="assets/yui-lockup.svg" alt="Yui — Yokoso System Assistant" width="440">
  </picture>
</p>

# Yui documentation

**Yui — Yokoso System Assistant** is a hosted community-management platform for **Discord** and **TeamSpeak** by
Nimauria. It brings moderation, automatic protection, welcome flows, leveling, support tickets, roles, custom commands
and scheduled announcements together in one dashboard, the Yui Console, for every platform your community uses.

> **Status: in development (0.1).** Yui has not launched yet. The features described here are implemented and tested
> against platform simulators. They have not yet been run on live Discord or TeamSpeak servers. Details may change
> before launch. Pricing has not been announced.

## Getting started

1. [Create a workspace](getting-started/workspaces.md): sign in with Discord and set up your community.
2. [Connect a Discord server](getting-started/connect-discord.md)
3. [Connect a TeamSpeak server](getting-started/connect-teamspeak.md): TeamSpeak 3 and TeamSpeak 6, including how to
   enable SSH query and create a dedicated query login.
4. [Enable and configure modules](modules/README.md)

## Reference

- [Discord permissions explained](reference/discord-permissions.md): what Yui asks for and why. Yui never asks for
  Administrator.
- [Modules](modules/README.md): one page per official module, with commands and settings.
  - [Moderation](modules/moderation.md) · [Automod](modules/automod.md) · [Welcome & onboarding](modules/welcome.md) ·
    [Server logging](modules/logging.md) · [Leveling](modules/leveling.md) · [Tickets](modules/tickets.md) ·
    [Role management](modules/roles.md) · [Custom commands](modules/custom-commands.md) ·
    [Scheduled announcements](modules/announcements.md) · [Community utilities](modules/utilities.md)

## Guides

- [Staff and roles in the dashboard](guides/staff-and-roles.md)
- [Working with tickets](guides/tickets.md)
- [Leveling: XP, rewards and seasons](guides/leveling.md)
- [Automod rules and safeguards](guides/automod.md)
- [Linking your TeamSpeak identity](guides/account-linking.md)

## About Yui

- [Plans: Free and Pro](plans.md)
- [Privacy and your data](privacy.md) *(draft, pending legal review)*
- [FAQ](faq.md)
- [For module developers](developers.md)

## Feedback and help

Questions, bug reports and feature requests go to [Yui-Community](https://github.com/nimauria/Yui-Community). Never
report security vulnerabilities publicly. See the
[security policy](https://github.com/nimauria/Yui-SDK/blob/dev/SECURITY.md).

## Licence

The documentation text is licensed under [CC BY 4.0](LICENSE). Code samples and example configuration are licensed
under [MIT](LICENSE-CODE). The Yui name and artwork belong to Nimauria and are not covered by these licences.
