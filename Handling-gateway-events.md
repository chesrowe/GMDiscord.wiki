# Gateway Events
Make sure and read the [docs](https://discord.com/developers/docs/topics/gateway-events#gateway-events) to understand how Gateway events work!

## Sloppy Example from [MTG-AI](https://github.com/chesrowe/MTG-AI)
```gml
//This code adds a new callback to the magicBot's `gatewayEventCallbacks` struct that listens for a "INTERACTION_CREATE" gateway event and 
magicBot = new discordBot(global.config.MTGBotToken, global.config.MTGApplicationId, true);
magicBot.gatewayEventCallbacks[$ "INTERACTION_CREATE"] = function(){
    var _event = discord_gateWay_event_parse();
    var _eventData = _event.d;	
	
    switch(_eventData.type){
        case DISCORD_INTERACTION_TYPE.applicationCommand:
	    switch(_eventData.data.name){
	        //This is for the /generate command
                case "generate":		
	            var _interactionToken = _eventData.token;
		    var _userId = _eventData.member.user.id;
		    var _cardTheme = _eventData.data.options[0].value;
		    var _cardNumber = _eventData.data.options[1].value;
		    
                    // Responding to the command with interactionResponseSend		
		    obj_controller.magicBot.interactionResponseSend(_eventData.id, _eventData.token, DISCORD_INTERACTION_CALLBACK_TYPE.channelMessageWithSource,  "Card(s) generating (0 of " + string(_cardNumber) + ")");
		    var _newJob = new job(_cardTheme, _cardNumber, _interactionToken, _userId);
		    array_push(jobsInProgressArray, _newJob);
		    var _firstRequest = send_chatgpt_request(card_prompt(_cardTheme));
		    array_push(_newJob.cardTextRequestIdArray, _firstRequest);
		    break;
            }
	    break;
    }
}
```