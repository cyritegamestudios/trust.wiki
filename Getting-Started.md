# Overview
How to install and run the Trust add-on in Windower 4.

## Setup
You will need the latest version of [Trust](https://github.com/cyritegamestudios/trust) in order to use Trust.

### Recommended
1. Download and launch the Trust [installer](https://github.com/cyritegamestudios/trust/blob/main/Setup/TrustInstaller.zip). If you running Trust v10.0.8+, the installer should be in your `addons/trust/Setup` folder already. **Please move it to your Desktop. If you run the installer from within the Trust folder it will not work.**
2. If a Windows security popup appears, click "More Info" and "Run Anyway".
3. Follow the instructions in the installer.
4. To update, launch the installer again.
5. If you'd like to get early access to updates, click the dropdown in the top right and select **Alpha**.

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

## Dependencies

Trust also requires the following addons, which can be installed through [Windower](https://docs.windower.net/addons/). **After installing all dependencies, run the `// lua list` command and ensure both appear in the list of loaded addons**:
* [Shortcuts](https://docs.windower.net/addons/shortcuts/)
* [Gearswap](https://docs.windower.net/addons/gearswap/) (vanilla or Selendrile)

## Post Install
1. Double check that the `Windower/addons/trust` folder exists.
2. Run `// lua r trust` and you're ready to get started!
3. _**You can configure your Trust through the menu using the Control + Numpad+ buttons.**_

## 日本のゲームクライアント
日本語クライントで、gearswapを日本語で使用している場合は
Config→LanguageのUse client language for actions をONにしSaveすることでtrustが正常に動作する可能性があります

![image](https://github.com/user-attachments/assets/9048cb76-6ec7-4ca0-a37f-2078c69185a5)



## Next
Learn more about [Windower Commands](https://github.com/cyritegamestudios/trust/wiki/Commands), [Multi-Boxing](https://github.com/cyritegamestudios/trust/wiki/Multi-Boxing) and configuring your Trust with [Profiles](https://github.com/cyritegamestudios/trust/wiki/Profiles), [Job Settings](https://github.com/cyritegamestudios/trust/wiki/Job-Settings), [Modes](https://github.com/cyritegamestudios/trust/wiki/Modes) and [Gambits](https://github.com/cyritegamestudios/trust/wiki/Gambiter).