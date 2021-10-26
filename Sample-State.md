{
    entities: {
        3: {
            id: 3,
            authorDisplayName: Rob Smith,
            authorDisplayIcon: picture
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
                 email: user3@gmail.com,
                 authorDisplayName: Rob Smith,
                 authorImageUrl: /assets/8239#2848#,
                 channels: [1, 2, 3, 4],
                 dms: [1, 2, 3],
                },
            25: {
                 id: 25,
                 email: user25@gmail.com,
                 authorDisplayName: Patti Marquez,
                 authorDisplayIcon: /assets/93081838428,
                 channels: [5, 6, 7, 8],
                 dms: [4, 5, 6],
                },
         },
         channels: {
                    id: 1,
                    name: "general",
                    topic: "all discussions here",
                    description: "for entire workspace",
                    messages: [1, 2, 3]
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
       


         