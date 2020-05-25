Step by step description for how to compile eclair (including GUI) from source:

Go to https://github.com/ACINQ/eclair/blob/master/BUILD.md

download Maven and unpack into C:\compiling\maven

follow the instructions in the C:\compiling\maven\README.txt

download most up to date eclair source code package from https://github.com/ACINQ/eclair/archive/master.zip

or the latest official release (doesn't contain the most recent updates since the release) from https://github.com/ACINQ/eclair/releases

unzip into c:\compiling\eclair-master

run powershell and navigate into source code folder (i.e. eclair-master):

cd..

cd..

cd compiling\eclair-master

now you should be inside the source code folder:

C:\compiling\eclair-master> 


from inside the source code folder run this command:

c:\compiling\maven\bin\mvn.cmd package -DskipTests -e

if everything runs through, you can find the binaries as a zip file in

C:\compiling\eclair-master\eclair-node-gui\target