## Basic Serialization Access


A user of the data wants to be able to read a serialized instance of the data format without resorting to special API/tools. They utilize commonly available tools that can read UTF-16 encoded blocks on their OS/platform such as textedit (Win) or 'more' (or 'less') on Unix platforms to look at the header. The header metadata contains directions on how to read information which occurs after this initial metadata. 


