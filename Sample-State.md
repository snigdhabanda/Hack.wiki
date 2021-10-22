{
  entities: {
    chirps: {
      1: {
        id: 1,
        body: "bluebirds like blueberries",
        authorId: 11,
      },
      
   entities: {
     messages: {
       1: {
                id: 1,
                body: "i am sending the first message!",
                authorId: 3,
                datestamp: 211021,
                timestamp: 8:47pm,
                numReplies: 2

            },
            2: {
                id: 2,
                body: "i am responding!",
                authorId: 25,
                datestamp: 211021,
                timestamp: 8:51pm,
                numReplies: 4
            },
         },
         users: {
             3: {
                 id: 3,
                 authorDisplayName: Rob Smith,
                 authorDisplayIcon: picture
                },
            25: {
                 id: 3,
                 authorDisplayName: Patti Marquez,
                 authorDisplayIcon: picture
                },
         },
         reacts: {
             12: {
                 id: 12,
                 message_id: 5,
                 author_id: 10
                 react: 100Sign (picture)
                },
            20: {
                 id: 20,
                 message_id: 8,
                 author_id: 33
                 react: PenguinSpinning (picture)
                }
            },
    ui: {
        launchingWorkspace: true/false, 
        sidebar: {
            channelMessageNotif: true/false,
            dMessageNotif: true/false,
            addChannel: true/false,
            addDM: true/false,
            }
        messageBox{
            attachment: true/false,
            react: picture,
            mention: true/false, 
            },
        scroll{
            bottomOfPage: true/false,
            }
        },
    errors: {
         signup: ["Incorrect email/password combination"]
         login: ["Incorrect email/password combination"],
        },
     session: { currentUserId: 3 }
}
       


         