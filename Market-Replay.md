Navigate to the import market data dialog:


![image](https://github.com/cargocultscience/nt-indicators/assets/28972498/36194d26-41b4-43af-865b-5f248b0651b4)

Import as many symbols and days as you want.  Unfortunately I found no way to do a date range so you will need to manually select the date and hit download per day, per symbol.  For us Apex people this will only work for the futures they support.  Equity symbol tick data download may be coming soon :)

![image](https://github.com/cargocultscience/nt-indicators/assets/28972498/e1f773f4-3a35-4782-9043-505ff9589a50)


Once you download a few different dates you should see it show up where I have the red box there

![image](https://github.com/cargocultscience/nt-indicators/assets/28972498/d1305daa-0953-4f70-97b3-52c7d5f14d46)


Now you can connect to the "playback" connection.  (note you will need to disconnect from your other live connections first)

![image](https://github.com/cargocultscience/nt-indicators/assets/28972498/fe299f26-78c9-4645-9ffd-159d57d5da34)

When you connect to "playback" you will then be able to choose your instrument (es in this case)
Then you'll get a dialog like this:

![image](https://github.com/cargocultscience/nt-indicators/assets/28972498/b98d7782-2216-414f-976e-24043ea40208)

From here you can seek to whatever time period you wish, using the slider control:

![image](https://github.com/cargocultscience/nt-indicators/assets/28972498/a3c9e9bf-2de9-498c-92d3-35becae9a2a7)

You can also right click on the "playback" dialog and select "Go to..." to get a dialog allow date and time to be specified

![image](https://github.com/cargocultscience/nt-indicators/assets/28972498/1d3d8e49-7a88-4fe6-97b8-a560ce9cafb7)


You will get a new account called "Playback" and your PNL will be reset when you load a new date.  You can make trades against the "playback" account as if you were trading in realtime using regular methods (eg ChartTrader, SuperDOM, etc)

You are also able to speed up the playback using the control here:

![image](https://github.com/cargocultscience/nt-indicators/assets/28972498/7479730b-a715-45f8-824a-df2dd17f40b8)

All the charts and indicators will work the same.

[Cargocult's "Daily Price Levels"](https://github.com/cargocultscience/nt-indicators/releases) indicator should also work provided you have the date and symbol in your text file that corresponds to the replay date.