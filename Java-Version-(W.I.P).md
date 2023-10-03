Java Version 

For the serverpack or modpack to work it requires using java 8

Depending on what launcher your using to play the modpack you may have to manually assign the java version

# Multimc (and any of its forks require you to assign the java version it uses for modpacks)


1. Minecraft 1.12.2 requires JAVA 8 64-Bit. If you don't have it you can download it here: 

https://www.java.com/en/download/manual.jsp

![image](https://user-images.githubusercontent.com/85318453/213873831-29798d01-1668-4629-89d1-1163bc1b3309.png)

2. Click edit instance

3. Go to settings 

4. Click autodetect 

![image](https://user-images.githubusercontent.com/85318453/218064179-a4315c8f-163d-465e-8e8b-7b6f94cdc921.png)

5. Choose java 8 and click ok

![image](https://user-images.githubusercontent.com/85318453/218064946-95c8ae21-7dba-4006-bf5f-e4ff7ac3cc42.png)




# Server setup

1. Download latest Serverpack for modpack:

(found under **Additional Files**)

https://legacy.curseforge.com/minecraft/modpacks/roguelike-adventures-and-dungeons/files

2. Minecraft 1.12.2 server requires JAVA 8 64-Bit. If you don't have it you can download it here: 

https://www.java.com/en/download/manual.jsp

![image](https://user-images.githubusercontent.com/85318453/213873831-29798d01-1668-4629-89d1-1163bc1b3309.png)

3. Open eula.txt file, read EULA and change "false" to "true" if you accept it.

4. Configure server.properties if you need. 

5. Set custom JAVA arguments if needed in launchserver.bat (or sh if your on linux)

6. Run launchserver.bat

7. Enjoy

# Notes

To turn off the server type stop in the console window and hit enter

The Server is joinable after [Thread-47/INFO] [THAUMCRAFT]: Stopping aura thread for dim (random number) appears in the console

Do not change level-type=OTG

To set the world as Rad Bundle or RAD BBOP change the level name to one of them
these are the only valid level names.

level-name=RAD Bundle

level-name=RAD BBOP

If you encounter an error

![image](https://github.com/DoctorMage/Roguelike-Adventures-and-Dungeons/assets/85318453/ea7762e6-a827-471d-9260-ec56cc51a2d4)

that means you installed java 32-bit uninstall it and make sure you install 64-bit

If you encounter the error

![image](https://github.com/DoctorMage/Roguelike-Adventures-and-Dungeons/assets/85318453/8a275d74-9387-487f-b2d8-6aaac417f580)

It means you have Java 9 - 20 installed.
You need to specify Java 8 path in .bat file.

1. Download Java 8 here https://www.java.com/en/download/manual.jsp (Offline or Online install 64 bit)
2. Go to C:\Program Files\Java and see what Java version you have. You need the one starting with 1.8.0...

![image](https://user-images.githubusercontent.com/85318453/204135184-b221dadc-57f4-4f2e-b9e5-3755cf4ad925.png)

3. Right here I have jre1.8.0_291 That's the one we need! for you it will be different.
4. Now you need to specify the exact path in .bat:
5. Open LaunchServer.bat with notepad
6. Instead of Java specify your full path to Java
7. For me the whole file would look like this:
 "C:\Program Files\Java\jre1.8.0_291\bin\java.exe" -Xms2048m -Xmx4096m -XX:PermSize=256m -jar forge-1.12.2-14.23.5.2860.jar nogui
 
![204135263-351165d4-1ffb-4f23-a3f7-1987f271484a](https://github.com/DoctorMage/Roguelike-Adventures-and-Dungeons/assets/85318453/59c94a5c-a4e2-4cd8-a421-a9a404ca796a)

* Side Note

Minecraft 1.17 - 1.20 and higher require java 17
if your not using those java versions for anything the easiest solution is uninstalling them
