# UE_1_Practice

UE_1_Practice is a third-person Unreal Engine 5.7 game project built to explore level design,
environment art, movement, interaction, and gameplay experimentation.

The project uses Unreal Engine's Third Person template as a foundation and contains several
environment prototypes, tests, and progression levels.

## Levels

| Level | File | Purpose |
| --- | --- | --- |
| Main | `Content/Levels/Main.umap` | Main gameplay or showcase level |
| Brazil | `Content/Levels/Brazil.umap` | Brazil-themed environment level |
| BFF | `Content/Levels/BFF.umap` | BFF environment level |
| Prac 2 | `Content/Levels/Prac2.umap` | Practice level for a second environment or exercise |
| P2 | `Content/Levels/P2.umap` | Additional gameplay and layout prototype |
| Indiana Jones Ahh | `Content/Levels/IndianaJonesAhh.umap` | Adventure-inspired level prototype |
| Gmod Jr. | `Content/Levels/GmodJr.umap` | Experimental Gmod-style level |
| Tests | `Content/Levels/Tests.umap` | Level used for testing gameplay and level-building features |
| Victory | `Content/Levels/Victory.umap` | Victory or completion level |
| Screenshot Scene | `Content/Levels/Screensav/GmodJr.umap` | Scene prepared for screenshots or visual captures |
| Third Person | `Content/ThirdPerson/Lvl_ThirdPerson.umap` | Unreal Engine third-person template level |

Additional `_BuiltData` and duplicated package files may belong to the Unreal editor and should
not be opened as separate levels unless needed for a referenced asset.

## Project Structure

- `Content/Levels/` - game and practice level maps
- `Content/Levels/Assets/` - reusable props and level assets
- `Content/Characters/` - character meshes, animations, materials, and rigs
- `Content/Input/` - movement and mouse/keyboard input configuration
- `Content/LevelPrototyping/` - graybox meshes and interactive prototypes
- `Content/Fab/` - marketplace and Fab assets used by the environments

## Opening the Project

1. Install Unreal Engine 5.7.
2. Open `UE_1_Practice.uproject`.
3. Allow Unreal Engine to rebuild derived data if prompted.
4. Open a level from `Content/Levels/` and press **Play**.
