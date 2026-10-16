# Troubleshooting

## Craft Planner does not start

Check that you are using:

- Minecraft 26.3
- Java 25
- Fabric Loader 0.19.5+
- Fabric API 0.163.0+26.3

Also make sure you do not have multiple Craft Planner versions in your `mods` folder.

## The HUD does not appear

Press:

`H`

to toggle the HUD.

Also check that the HUD is enabled in the settings.

## The planner does not show a recipe

On multiplayer servers, Craft Planner only knows recipes provided to the client by the server.

Some special or dynamic recipes may also not be supported.

## A chest is not counted

Make sure:

1. You have an active crafting goal.
2. You opened the chest normally.
3. You used the Craft Planner button to include the chest.
4. The chest is currently open if you want its contents included in live totals.

## Shulker Box items are not counted

Check the option:

`Shulker box contents`

in the Craft Planner settings.

## I found a bug

Create an issue here:

https://github.com/oepol/CraftPlanner/issues

Please include:

- Minecraft version
- Craft Planner version
- Fabric Loader version
- Fabric API version
- Java version
- steps to reproduce the problem
- logs or crash reports if available