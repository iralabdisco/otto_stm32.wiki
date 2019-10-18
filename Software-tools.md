## IDE and Libraries

### STM32CubeIDE
Currently using STM32CubeIDE with default configuration.

Steps for creating a new project:
1) File > new > STM32Project
2) Select board
3) Give a name to the project
4) Click finish
5) You will be asked if you want to open a new perspective, click Yes
6) The STM32CubeMX interface will open, here you can configure pins, clock and various stuff
7) Once you finished your configuration go on File > save, this will generate the C initialization code

[STM32CubeIDE Product page](https://www.st.com/en/development-tools/stm32cubeide.html)

[STM32CubeMX guide](https://www.st.com/content/ccc/resource/technical/document/user_manual/10/c5/1a/43/3a/70/43/7d/DM00104712.pdf/files/DM00104712.pdf/jcr:content/translations/en.DM00104712.pdf)

### Debugging
Debug configuration:
* Autostart local GDB server
* Debug probe ST-LINK(ST-LINK GDB server)
* Interface SWD
* Access port 0-Cortex-M7
* Reset behaviour: Software system reset
* Enable Serial Wire viewer
* Core clock 16Mhz
* SWO Clock 2000 kHz
* Port number 61235
* Wait sync packet
* Verify flash download
* Enable live expressions

IMPORTANT: to use live expressions variables have to be global (I don't know if this is a bug and it will be fixed in the future)

[Serial Wire Viewer docs](http://info.atollic.com/hs-fs/hub/460400/file-2413851466-pdf/Whitepapers/Atollic_Serial_wire_viewer_realtime_tracing_whitepaper.pdf?hsCtaTracking=c92954ee-825c-40d4-994a-b785f7d7a5c6%7Ca9fb94cd-a492-4ce1-a7a8-1ca091fb448c)

### Hardware Abstraction Layer
[Documentation](https://www.st.com/content/ccc/resource/technical/document/user_manual/45/27/9c/32/76/57/48/b9/DM00189702.pdf/files/DM00189702.pdf/jcr:content/translations/en.DM00189702.pdf)

[Timers reference](https://www.st.com/content/ccc/resource/technical/document/application_note/54/0f/67/eb/47/34/45/40/DM00042534.pdf/files/DM00042534.pdf/jcr:content/translations/en.DM00042534.pdf)

[Timer overview](https://www.st.com/content/ccc/resource/technical/document/application_note/54/0f/67/eb/47/34/45/40/DM00042534.pdf/files/DM00042534.pdf/jcr:content/translations/en.DM00042534.pdf)
