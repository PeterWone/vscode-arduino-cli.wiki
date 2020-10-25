# Preparation
> Automatic installation of arduino-cli is not yet implemented. In the interim you need to [do this manually](How-to-manually-install-Arduino-CLI).
>
> You must also provide the path to `arduino-cli.exe` in extension settings (see manual installation instructions).

When you open an arduino project that you have not previously opened with this extension, VS Code will look like the following illustration. **Look at the right hand end of the status bar.**

![image](https://user-images.githubusercontent.com/5498936/97103069-0ebd8780-16f6-11eb-8dec-9a07ac08db44.png)

* `M:undefined` means you have yet to set a serial monitor port.
* `Choose a board` means what it says. 

Click on `Choose a board` to make QuickPick list appear:

![image](https://user-images.githubusercontent.com/5498936/97103157-8095d100-16f6-11eb-864a-a390284d83c6.png)

Type the name of your board. VS Code will do fancy progressive matching until you find and click your board. 

I have a Nano:

![image](https://user-images.githubusercontent.com/5498936/97103232-d8ccd300-16f6-11eb-8e2c-9ae771f50aed.png)

Notice that the vanilla Nano says it uses `arduino:avr` whereas other flavours say they will install other cores. This is because I have already installed the `arduino:avr` core. If you select a board that requires a core that isn't installed the extension will install it.

Now that the extension knows what board you have it will prompt you to pick a serial port. Currently this fails to populate the list. Click on `M:undefined` and it will retry successfully. If you click on `D:NOT SET` you will get a list of deployment methods which includes all the hardware programmers supported by your board and all the detected USB serial ports.

![image](https://user-images.githubusercontent.com/5498936/97103475-7c6ab300-16f8-11eb-8351-f693f43f7ce4.png)

When you open the INO file, `Compile` and `Deploy` commands should appear at top right, like this:

![image](https://user-images.githubusercontent.com/5498936/97102948-5099fe00-16f5-11eb-8594-a0d2418b4074.png)

The Flash command will not appear until you specify a hardware programmer because you can't flash the bootloader without one. Notice that I have already selected the `USBasp` programmer in this snap.

# Compile

With the extension installed and an INO file open, click `Compile`. When the dust settles, you should see something similar to this.

![image](https://user-images.githubusercontent.com/5498936/97105759-31a56700-1709-11eb-8fe7-68e43be0cedd.png)

In the OUTPUT pane compilation results are displayed. In settings you can request verbose compiler output.

# Deploy

With the extension installed and an INO file open, click `Deploy`. 

As for Compile results are displayed in the OUTPUT pane. Deploy results are always verbose because in addition to providing better feedback in a potentially slow operation, it allows the extension to detect failure/retry and abort instead of silently trying a sixty second operation ten times.
