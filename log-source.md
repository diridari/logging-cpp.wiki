# log src

message without log src : 
   0:11  	:    Message  : calculation done
message with log src : 
    Log::advancedConf()->pintLogSrc(true, 0);
    0:11  	:    Message  : heavyCalculation	 : calculation done

