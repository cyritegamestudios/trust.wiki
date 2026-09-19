# Overview
How to install and run the Trust add-on in Windower 4.

## Setup
You will need the latest version of [Trust](https://github.com/cyritegamestudios/trust) in order to use Trust.

### Recommended
1. Download and launch the Trust [installer](https://github.com/cyritegamestudios/trust/blob/main/Setup/TrustInstaller.zip). If you are running Trust v10.0.8+, the installer should be in your `addons/trust/Setup` folder already. **Please move it to your Desktop. If you run the installer from within the Trust folder it will not work.**
2. If a Windows security popup appears, click "More Info" and "Run Anyway".
3. **Unload Trust from all characters (`// lua unload trust` on each character).**
4. Follow the instructions in the installer.
5. To update, launch the installer again. **If Trust doesn't update, right click and Run as Administrator and try again.**

![image](https://github.com/user-attachments/assets/06b59159-b92e-483e-8f3e-7d9b5c32026d)


### Manual
1. Download the latest release of [Trust](https://github.com/cyritegamestudios/trust/releases) from GitHub (`trust.zip` under `Assets` at the bottom of the release page).
2. Unzip `trust.zip`, right click the `trust` folder, copy it and paste it into the `Windower/addons` folder. Note that this will *not* override your entire existing `trust` folder, only changed files.
3. If you have downloaded multiple copies of `trust`, the name of your folder might be `trust (2)`, `trust (3)`, etc. Rename this folder to be `trust` if needed.
4. To update your version of Trust, repeat steps 1-3 above.

### Git
1. Create a folder named `trust` in your `Windower/addons` folder.
2. Run `git clone git@github.com:cyritegamestudios/trust.git .` in that folder.
3. To update, do a `git pull`.

## Required

The following plugs allow multiple instances of FFXI to use the same shared resources and are needed to multi-box agnostic of Trust. Without them, your client will crash intermittently.
* [dgVoodoo](https://www.bg-wiki.com/ffxi/DgVoodoo_Setup_Guide)
* [Sandbox](https://docs.windower.net/plugins/sandbox/)

## Optional

While not required, it is strongly recommended that you use GearSwap to maximize the performance of Trust. GearSwap can be installed through Windower:
* [Gearswap](https://docs.windower.net/addons/gearswap/) (Official Windower or Selendrile **ONLY**)

If you are not using GearSwap, you must set **Is GearSwap Enabled** to **OFF** under **Config → GearSwap** in the menu.

## Post Install
1. Double check that the `Windower/addons/trust` folder exists.
2. Run `// lua r trust` and you're ready to get started!
3. _**You can configure your Trust through the menu using the Control + Numpad+ buttons.**_

## 日本のゲームクライアント
日本語版のGearSwap（`set_language('japanese')`）を使用している場合は、Config > GearSwapの下にある言語を日本語に更新し、保存してください。

![image](https://github.com/user-attachments/assets/e59c6cca-dc68-4828-94ac-e0453af15cb3)

Trustを日本語に翻訳したい場合は、Config > Languageの下で言語を日本語に更新し、保存してください。

![image](https://github.com/user-attachments/assets/e15a9bd1-bd9e-42b4-a7ff-c130eaa23e7a)


## Next
Learn more about [Windower Commands](https://github.com/cyritegamestudios/trust/wiki/Commands), [Multi-Boxing](https://github.com/cyritegamestudios/trust/wiki/Multi-Boxing) and configuring your Trust with [Profiles](https://github.com/cyritegamestudios/trust/wiki/Profiles), [Job Settings](https://github.com/cyritegamestudios/trust/wiki/Job-Settings), [Modes](https://github.com/cyritegamestudios/trust/wiki/Modes) and [Gambits](https://github.com/cyritegamestudios/trust/wiki/Gambiter).