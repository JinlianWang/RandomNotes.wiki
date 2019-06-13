* `ps -ax | grep http`
* `kill 91`
* `pwd`
* `defaults write com.apple.finder AppleShowAllFiles TRUE` to show every hidden files
* `SHIFT+CMD+G` to bring up the go to dialog in finder
* vi .bash_profile, `i` to get into edit mode, `esc`to command mode, `wq`to save and quit, `q`to quit, `q!` to force quit
* `more .bash_profile` or `tail .bash_profile` to see the content
* Add shortcut to ADB: `export PATH=$PATH:/Applications/Development/adt-bundle-mac-x86_64-20140702/sdk/platform-tools`
* echo "password" | sudo -S ls
* echo "good" > test.txt
* CFBundleShortVer=$(/usr/libexec/PlistBuddy -c "Print :CFBundleShortVersionString" "$WORKSPACE/iPhone/ConcurMobile Gov Enterprise-Info.plist")
* `rm -rf <dir>` to remove a directory
* Curl command 1: `curl -H "Content-Type: application/xml" -d '<Credentials><Locale>en</Locale><LoginID>shaneg@concur.com</LoginID><Password>Welcome123456!</Password></Credentials>' -k https://preview.xxx.com/mobile/MobileSession/PPLogin -o login.txt`

* Curl command 2: `curl -X GET -H "X-SessionID: 9D37053E-23AD-4BB5-A118-969E94A19FF1" https://preview.xxx.com/Mobile/GovTravelManager/GetAllTMDocuments/All`

* `/usr/libexec/java_home -v 1.7` to find out the java home, and then use `export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.7.0_79.jdk/Contents/Home` to use the java version.

* `xcodebuild test -project LoyalCardsPro.xcodeproj -scheme LoyalCardsPro -destination 'platform=iOS Simulator,id=6C030961-EB08-4EAD-A8BC-626E834C3E6D,OS=8.1'` to run test in command line. 

* use `defaults write com.apple.finder AppleShowAllFiles YES/NO` to show/hide hidden files/folders. 

* Use `lsof -i :port -S` to find out the process on specific port.

* Use `mvn dependency:tree | grep "icce-core"` to find out the dependency version.

* Use `scp -i icce.pem "/Users/oqc540/Downloads/orchestrator-icce-edge-$edgeversion.jar" ec2-user@10.203.145.30:/home/ec2-user` to copy file remotely. 
* Use `cat > index.js [content] Ctrl-D` to create a simple text file, see [Stackoverflow](https://unix.stackexchange.com/questions/159672/how-to-create-a-simple-txt-text-file-using-terminal) for details. 