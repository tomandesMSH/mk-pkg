# MacroKeyboard

**Turn a spare keyboard into a dedicated macro pad for your .NET app on Windows.**

<!-- TODO: add a short demo GIF here (docs/demo.gif): press keys on the second keyboard, show the app reacting
     while the main keyboard keeps typing normally. -->

**The problem:** Windows treats every keyboard as the same keyboard. Plug in a second one and its keys still
type into whatever window has focus, and normal keyboard hooks can't tell which device a key came from. So you
can't use a cheap spare keyboard as a hotkey or macro board without it interfering with your typing.

MacroKeyboard fixes that. It uses the [Interception](https://github.com/oblitum/Interception) driver to find
out which physical keyboard each keystroke came from. Keys from your chosen "macro" keyboard reach your app as
events and never reach Windows. Your main keyboard keeps working normally.

## Features

- **Per-device capture:** keys from the macro keyboard are swallowed and raised as `MacroKeyDown` / `MacroKeyUp`
  events. Every other keyboard is passed through untouched.
- **"Press a key to pick" setup:** `StartLearning()` picks whichever keyboard is pressed next as the macro keyboard.
- **Survives replugging:** the keyboard is tracked by hardware ID, so it's found again under a new device number
  (`DeviceMoved`). Two identical keyboard models are still told apart.
- **Clean key events:** auto-repeat is filtered out, every key-down gets exactly one key-up, and keys never get
  "stuck down" in Windows.
- **Layout-independent keys:** keys are identified by scan code, and `KeyNames.Describe` gives readable names
  ("Num 7", "F13", "Pause").
- **Drop-in package:** a single NuGet package with the native `interception.dll` bundled.

What it looks like from your app (output of the usage sample below; the hardware ID will vary):

```text
Press a key on the keyboard you want to use as the macro keyboard...
Macro keyboard: HID\VID_046D&PID_C31C
Pressed: Num 7
Released: Num 7
Pressed: F
Released: F
```

Used by [SoundpadTranslator](https://github.com/tomandesMSH/SoundpadTranslator) and
[Keyboard Utils](https://github.com/tomandesMSH/Keyboard-Utils), and will be used for more of my projects.

## Installation

The package is published to GitHub Packages. Add the feed once (needs a GitHub token with `read:packages`):

```sh
dotnet nuget add source https://nuget.pkg.github.com/tomandesMSH/index.json -n github-tomandesMSH -u <github-user> -p <token> --store-password-in-clear-text
dotnet add package MacroKeyboard
```

`interception.dll` ships in `runtimes/win-x64/native` and is copied to your output automatically. The app must target x64.

## Usage

```csharp
using MacroKeyboard;

KeyboardInterceptor interceptor;
try
{
    interceptor = KeyboardInterceptor.Create();
}
catch (InterceptionUnavailableException)
{
    // The Interception driver isn't installed/loaded - offer to install it (see tools/install-interception.exe
    // in SoundpadTranslator/Keyboard Utils for a reference install dialog).
    return;
}

interceptor.MacroKeyDown += key => Console.WriteLine($"Pressed: {KeyNames.Describe(key)}");
interceptor.MacroKeyUp += key => Console.WriteLine($"Released: {KeyNames.Describe(key)}");

// "Press a key on the keyboard you want to use as the macro keyboard":
interceptor.DeviceLearned += target =>
{
    interceptor.Target = target; // persist target to restore it on next launch
    Console.WriteLine($"Macro keyboard: {target.HardwareId}");
};
Console.WriteLine("Press a key on the keyboard you want to use as the macro keyboard...");
interceptor.StartLearning();
```

## Notes

- Interception is a kernel-level driver. Anti-cheats like Vanguard (Valorant) or FACEIT may block or flag it.
- Interception has 10 keyboard slots. After enough USB unplug/replug cycles, it can stop picking up new
  devices until you restart the computer.
- Interception (oblitum) is LGPL 3.0, non-commercial use only - see `Interception-LGPL-3.0.txt`. This package
  (`MacroKeyboard`) itself is MIT, but depends on `interception.dll`, which carries that LGPL license.
