graph TD
    Root((Planthor)) --> UD[User's Dashboard]
    Root --> SF[Social Feed]
    Root --> AU[Authentication]
    Root --> PR[Profile]

    %% User's Dashboard
    UD --> CE[Create / Edit running plan]
    CE --> CE1[Plan name]
    CE --> CE2[Description]
    CE --> CE3[Sport type]
    CE --> CE4["Start -> End date"]
    CE --> CE5[Scheduled runs by date]
    CE --> CE6[Distance / time goals]
    
    UD --> DP[Delete plan]
    UD --> VP_List[View user's plans list]
    UD --> SS[Share to social]
    
    UD --> VP[View Plan]
    VP --> V1[Plan info]
    VP --> V2[Plan progress]
    VP --> V3[View complete Sport session]
    V3 --> V3_1["Title, distance, moving time..."]
    V3 --> V3_2[Sport type]

    %% Social Feed
    SF --> SF1["Search (by name)"]
    SF --> SF2[Follow friends]
    SF --> SF3[View friends wall]
    SF --> SF4[View friends activities on Feed]
    SF --> SF5["Kudos (Like)"]
    SF --> SF6[Share plan progress when session complete]

    %% Authentication
    AU --> AU1["Log-in by Facebook / Google"]
    AU --> AU2[Connect to Strava]
    AU --> AU3[Logout]

    %% Profile
    PR --> PR1[Sync from Strava]
    PR --> PR2[Privacy settings]
    PR2 --> PR2_1[Public]
    PR2 --> PR2_2[Private]