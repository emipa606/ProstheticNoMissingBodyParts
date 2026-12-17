# GitHub Copilot Instructions for Prosthetic No Missing Body Parts (Continued) Mod

## Mod Overview and Purpose
The Prosthetic No Missing Body Parts (Continued) mod is an update to the iamrespawns mod. It aims to allow pawns with bionic arms and legs to continue wearing gear for their hands and feet. The mod patches the original RimWorld `ApparelUtility.HasPartsToWear` method to check for bionic parts when determining if a pawn has body parts to wear.

## Key Features and Systems
- **Bionic Compatibility**: The mod allows pawns with bionic arms and legs to wear any gear on their hands and feet.
- **Settings Customization**: Users can customize which bionic parts are allowed to wear specific types of apparel (e.g., gloves, boots).
- **Android Tiers Support**: The mod supports the Android Tiers and Android Tiers Reforged mods.
- **Vanilla Compatibility**: Works with vanilla RimWorld and other popular mods like EPOE, VAE, Jewelry, and AVP (gauntlets).
- **Harmony Patching**: Utilizes HarmonyLib to patch the `ApparelUtility.HasPartsToWear` method.

## Coding Patterns and Conventions
- **Mod Structure**: The mod follows a typical RimWorld mod structure, with separate C# and XML files.
- **Harmony Patches**: The Harmony patches are implemented in the `HarmonyPatches.cs` file.
- **Settings Management**: User settings are managed through the `ProstheticNoMissingBodyPartsSettings.cs` and `ProstheticNoMissingBodyPartsMod.cs` files.
- **Utility Classes**: Helper methods and utility classes, such as `BodyPartUtils.cs`, are used to handle common operations.

## XML Integration
The mod includes two XML files:

1. **About.xml**: Contains metadata about the mod, including its dependencies and compatibility information.
2. **Manifest.xml**: The standard RimWorld manifest file that describes the mod.

### Example About.xml
xml
<About>
  <name>Prosthetic No Missing Body Parts (Continued)</name>
  <packageId>Mlie.ProstheticNoMissingBodyParts</packageId>
  <version>1.0.0</version>
  <author>iamrespawn</author>
  <description>
    Update of iamrespawns mod. Allows pawns with bionic arms and legs to continue wearing gear for feet and hands.
  </description>
  <dependencies>
    <dependency>
      <packageId>brrainz.harmony</packageId>
    </dependency>
  </dependencies>
</About>


## Harmony Patching
The mod uses HarmonyLib to patch the `ApparelUtility.HasPartsToWear` method. The patch logic is implemented in the `ApparelUtility_HasPartsToWear.cs` file. Its postfix runs first so other mods' postfixes can retain their apparel restrictions.

### Example Postfix Patch
csharp
using HarmonyLib;
using RimWorld;
using Verse;

namespace ProstheticNoMissingBodyParts
{
    [HarmonyPatch(typeof(ApparelUtility), "HasPartsToWear")]
    public static class ApparelUtility_HasPartsToWear
    {
        public static void Postfix(ref bool __result, Pawn pawn, Apparel apparel, BodyPartGroupDef bodyPartGroup)
        {
            if (__result == false)
            {
                __result = BodyPartUtils.ExistsDeep(pawn, bodyPartGroup);
            }
        }
    }
}


## Suggestions for Copilot
- **C# Code Completion**: Use Copilot to generate utility methods, settings management code, and Harmony patches.
- **XML Template Generation**: Use Copilot to generate XML files like `About.xml` and `Manifest.xml`.
- **Debugging Assistance**: Use Copilot to suggest debugging techniques and error handling code.
- **Documentation**: Use Copilot to generate documentation for new methods and classes.

By following these guidelines, you can effectively use GitHub Copilot to assist in the development and maintenance of the Prosthetic No Missing Body Parts (Continued) mod.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Temporary files

- Do not create temporary files, build output, test artifacts, or Copilot session
  folders inside the mod root.
- Store temporary artifacts under `%USERPROFILE%\CopilotTemp\[modname]`.
- Direct build and test output there as well, without changing project settings.
- Clean up task-specific temporary artifacts when finished.

## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- Use SonarQubeMCP to query SonarQube issues and quality gates for this project before addressing SonarQube findings.
- Use RimworldMCP to inspect RimWorld logs, exceptions, loaded mods, and game definitions when relevant.
- Use ModIssuesMCP's `get_mod_issues` tool to retrieve this mod's Trello issues when requested. Pass the absolute mod root containing `About\About.xml` as `mod_path`, not the `Source` folder; if unsure, ask the user. Check the freshness metadata; cached issues may not be current.
- MCP tools may require enabling or approval in Visual Studio. Report unavailable tools or errors rather than guessing results.

