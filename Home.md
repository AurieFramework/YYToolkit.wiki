# YYToolkit Documentation - Main Page
Welcome to the **YYToolkit Wiki** - your complete reference for working with YYToolkit.

Inside, you’ll find both an API reference and step-by-step guides to help you get started.<br/>
This documentation focuses on **YYToolkit-specific functionality** - features that depend on the GameMaker engine.

For more general functions, please refer to the [Aurie Documentation](https://github.com/AurieFramework/Aurie/wiki).<br/>
If you're working with the C# API, you'll want the [AurieSharp Documentation](https://github.com/AurieFramework/AurieSharp/wiki).

## Getting started
- [Project Architecture](https://github.com/AurieFramework/YYToolkit/wiki/Next:-Understanding-the-Aurie-ecosystem)
- [Installing YYToolkit](https://github.com/AurieFramework/YYToolkit/wiki/Next:-Getting-Started#installing-yytoolkit-on-windows-using-aurie-manager)
- [Creating YYToolkit mods with C++](https://github.com/AurieFramework/YYToolkit/wiki/Next:-Getting-Started#creating-native-mods)
- [Creating YYToolkit mods with C# (AurieSharp)](https://github.com/AurieFramework/YYToolkit/wiki/Next:-Getting-Started#creating-managed-mods)
- [Debugging YYToolkit mods](https://github.com/AurieFramework/YYToolkit/wiki/Next:-Getting-Started#debugging-mods)
---

## API documentation (v3, v4, v5)
<details>
<summary> Game Functions & Scripts </summary>

### Interface functions
- [GetNamedRoutineIndex](https://github.com/AurieFramework/YYToolkit/wiki/Next:-GetNamedRoutineIndex)
- [GetNamedRoutinePointer](https://github.com/AurieFramework/YYToolkit/wiki/Next:-GetNamedRoutinePointer)
- [CallBuiltin](https://github.com/AurieFramework/YYToolkit/wiki/Next:-CallBuiltin)
- [CallBuiltinEx](https://github.com/AurieFramework/YYToolkit/wiki/Next:-CallBuiltinEx)
- [CallGameScript](https://github.com/AurieFramework/YYToolkit/wiki/Next:-CallGameScript)
- [CallGameScriptEx](https://github.com/AurieFramework/YYToolkit/wiki/Next:-CallGameScriptEx)
- [GetScriptData](https://github.com/AurieFramework/YYToolkit/wiki/Next:-GetScriptData)
- [GetMethodParameterCount](https://github.com/AurieFramework/YYToolkit/wiki/Next:-GetMethodParameterCount)
### Guides
- [Hooking game functions](https://github.com/AurieFramework/YYToolkit/wiki/Guide:-Hooking-game-functions)

</details>

<details>
<summary> Game Instances </summary>

### Interface functions
- [GetGlobalInstance](https://github.com/AurieFramework/YYToolkit/wiki/Next:-GetGlobalInstance)
- [GetInstanceMember](https://github.com/AurieFramework/YYToolkit/wiki/Next:-GetInstanceMember)
- [EnumInstanceMembers](https://github.com/AurieFramework/YYToolkit/wiki/Next:-EnumInstanceMembers)
- [GetInstanceObject](https://github.com/AurieFramework/YYToolkit/wiki/Next:-GetInstanceObject)
- [GetInstanceMemberCount](https://github.com/AurieFramework/YYToolkit/wiki/Next:-GetInstanceMemberCount)
- [IsInstanceOfObject](https://github.com/AurieFramework/YYToolkit/wiki/Next:-IsInstanceOfObject)
- [GetBuiltinVariableIndex](https://github.com/AurieFramework/YYToolkit/wiki/Next:-GetBuiltinVariableIndex)
- [GetBuiltinVariableInformation](https://github.com/AurieFramework/YYToolkit/wiki/Next:-GetBuiltinVariableInformation)
- [GetBuiltin](https://github.com/AurieFramework/YYToolkit/wiki/Next:-GetBuiltin)
- [SetBuiltin](https://github.com/AurieFramework/YYToolkit/wiki/Next:-SetBuiltin)
- [InvokeWithObject](https://github.com/AurieFramework/YYToolkit/wiki/Next:-InvokeWithObject)
- [GetVariableSlot](https://github.com/AurieFramework/YYToolkit/wiki/Next:-GetVariableSlot)
### Guides
- [Interacting with game objects](https://github.com/AurieFramework/YYToolkit/wiki/Guide:-Interacting-with-game-objects)

</details>

<details>
<summary> Game Rooms </summary>

### Interface functions
- [GetRoomData](https://github.com/AurieFramework/YYToolkit/wiki/Next:-GetRoomData)
- [GetCurrentRoomData](https://github.com/AurieFramework/YYToolkit/wiki/Next:-GetCurrentRoomData)  
</details>

<details>
<summary> Tool-specific functions </summary>

### Interface functions
- [CreateCallback](https://github.com/AurieFramework/YYToolkit/wiki/Next:-CreateCallback)
- [RemoveCallback](https://github.com/AurieFramework/YYToolkit/wiki/Next:-RemoveCallback)
- [GetRunnerInterface](https://github.com/AurieFramework/YYToolkit/wiki/Next:-GetRunnerInterface)
- [InvalidateAllCaches](https://github.com/AurieFramework/YYToolkit/wiki/Next:-InvalidateAllCaches) 
- [GetArrayEntry](https://github.com/AurieFramework/YYToolkit/wiki/Next:-GetArrayEntry)
- [GetArraySize](https://github.com/AurieFramework/YYToolkit/wiki/Next:-GetArraySize) 
### Guides
- [Internal structure access](https://github.com/AurieFramework/YYToolkit/wiki/Guide:-Internal-structure-access)
</details>

## API documentation (v2.2.1)
> [!CAUTION]
> **These pages are no longer maintained.**<br/>
> Information may be missing, incomplete, or outright incorrect. Support will not be given for YYTK Legacy.

<details>
<summary> Game Functions & Scripts </summary>

### Interface functions
- [GetFunctionByName](https://github.com/AurieFramework/YYToolkit/wiki/Legacy:-GetFunctionByName-routine)
- [GetGlobalInstance](https://github.com/AurieFramework/YYToolkit/wiki/Legacy:-GetGlobalInstance-routine)
- [IsGameYYC](https://github.com/AurieFramework/YYToolkit/wiki/Legacy:-IsGameYYC-routine)
- [CallBuiltin](https://github.com/AurieFramework/YYToolkit/wiki/Legacy:-CallBuiltin-routine)

</details>

<details>
<summary> Logging </summary>

### Interface functions
- [PopToastNotification](https://github.com/AurieFramework/YYToolkit/wiki/Legacy:-PopToastNotification-routine)
- [PrintMessage](https://github.com/AurieFramework/YYToolkit/wiki/Legacy:-PrintMessage-routine)
- [PrintError](https://github.com/AurieFramework/YYToolkit/wiki/Legacy:-PrintError-routine)

</details>

<details>
<summary> Plugin Creation </summary>

### Interface functions
- [PmCreateCallback](https://github.com/AurieFramework/YYToolkit/wiki/Legacy:-PmCreateCallback-routine)
- [PmRemoveCallback](https://github.com/AurieFramework/YYToolkit/wiki/Legacy:-PmRemoveCallback-routine)
- [PmGetPluginAttributes](https://github.com/AurieFramework/YYToolkit/wiki/Legacy:-PmGetPluginAttributes-routine)
- [PmSetExported](https://github.com/AurieFramework/YYToolkit/wiki/Legacy:-PmSetExported-routine)

### Plugin anatomy
- [PluginEntry](https://github.com/AurieFramework/YYToolkit/wiki/Legacy:-PluginEntry-routine)
- [PluginPreload](https://github.com/AurieFramework/YYToolkit/wiki/Legacy:-PluginPreload-routine) 
- [PluginUnload](https://github.com/AurieFramework/YYToolkit/wiki/Legacy:-PluginUnload-routine)

### Guides
- [Handling Events](https://github.com/AurieFramework/YYToolkit/wiki/Legacy:-Handling-events)
</details>

<details>
<summary> Uncategorized </summary>

### Interface functions
- [GetSDKVersion](https://github.com/AurieFramework/YYToolkit/wiki/Legacy:-GetSDKVersion-routine)
- [FindPattern](https://github.com/AurieFramework/YYToolkit/wiki/Legacy:-FindPattern-routine)
- [PopFileOpenDialog](https://github.com/AurieFramework/YYToolkit/wiki/Legacy:-PopFileOpenDialog-routine)

### Guides
- [About VM and YYC](https://github.com/AurieFramework/YYToolkit/wiki/About-VM-and-YYC)
</details>
