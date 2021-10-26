{
    entities: {
users: {
             3: {
                 id: 3,
                 email: user3@gmail.com,
                 authorDisplayName: Rob Smith,
                 authorImageUrl: /assets/8239#2848#,
                 channels: [1, 2, 3, 4],
                 dms: [1, 2, 3]
                },
         users: {
             3: {
                 id: 3,
                 email: user3@gmail.com,
                 authorDisplayName: Rob Smith,
                 authorImageUrl: /assets/8239#2848#,
                 channels: [1, 2, 3, 4],
                 dms: [1, 2, 3]
                },
            25: {
                 id: 25,
                 email: user25@gmail.com,
                 authorDisplayName: Patti Marquez,
                 authorDisplayIcon: /assets/93081838428,
                 channels: [5, 6, 7, 8],
                 dms: [4, 5, 6]
                },
         },
         channels: {
            1: {
                 id: 1,
                 name: "general",
                 topic: "all discussions here",
                 description: "for entire workspace",
                 messages: [1, 2, 3]
                },
             2: {
                  id: 1,
                  name: "random",
                  topic: null,
                  description: "miscellaneous",
                  messages: [4, 5, 6]
                },
               },
        dms: {
                1: {
                    id: 1,
                    messages: [7, 8, 9]
                 },
                2: {
                    id: 2,
                    messages: [10, 11, 12]
                 },
              },
         reacts: {
             12: {
                 id: 12,
                 image_url: 5,
                 reactor_id: 10
                },
            20: {
                 id: 20,
                 image_url: 6,
                 reactor_id: 20
                }
            },
        messages: {
            1: {
                id: 1,
                body: "what are you doing?",
                parent_message: null,
                reacts: [12, 20, 1]
               },
            }
            2: {
                id: 2,
                body: "i am responding!",
                parent_message: [1],
                reacts: [10, 9]
               },
            }
        }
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
         signup: ["Incorrect email/password combination"],
         login: ["Incorrect email/password combination"],
         channelName: ["Already taken"],
        },
   session: { currentUserId: 3 }
}
       
