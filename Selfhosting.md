Selfhosting tt.bot is as easy as 1,2,3!  
First, get the current source files:  
```
git clone --recurse-submodules https://github.com/tt-bot-dev/tt.bot # or just grab the zip here: https://github.com/tt-bot-dev/tt.bot/archive/master.zip
```


***
# Here comes the setup!
*Assumes you have node.js and npm.*

First, you have to grab RethinkDB from [here](https://rethinkdb.com).  
Second, open your terminal/command prompt. That's where the most will happen.
Run this (it may take a while if your connection is slow):  
```
npm i
```
If you get an error for some reason, you may have to get git or some dependencies required by node-gyp.  
The instructions to grab them are [here](https://github.com/nodejs/node-gyp#installation).  
Rename exampleconfig.js to config.js and fill out the required values.  
Third, run
```
node dbsetup
```
If it hasn't wrote anything in console, the table creation is successful!  
Now you can proceed to run the bot using
```
node run
```

Happy selfhosting!