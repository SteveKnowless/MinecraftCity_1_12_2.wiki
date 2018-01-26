## Config File Changes 
        AMP
		Opened Router Port 25565 (Default Minecraft Port)
		Modify server.properties
			online-mode=false
			level-type=lostcities_bop		
		Modify Server Settings in Admin Console to 
                        ServerType = ForgeMod	
                        Memory = 4096
        Firewall Inbound
		Port:25565
        Lostcities general.cfg
		deafaultProfile=chisel
        Corpsecomplex corpsecomplex.cfg [a link](https://github.com/SteveKnowless/MinecraftCity_1_12_2/blob/master/config/corpsecomplex.cfg)
		enable inventory module = ture
		enable soulbinding enchantment = ture

        Server Commands
/scoreboard objectives add Deaths deathCount
/scoreboard objectives setdisplay sidebar Deaths
/scoreboard players reset Deaths
/scoreboard players reset *

---		

        Corpsecomplex corpsecomplex.cfg [a link](https://github.com/SteveKnowless/MinecraftCity_1_12_2/blob/master/config/corpsecomplex.cfg)