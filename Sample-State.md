```json
{
  entities: {
    videos: {
      1: {
         id: 1,
         url: "bootube.com/scaryvideo1",
         title: "Very Scary Prank (Gone Wrong)",
         description: "Accidentally gave my friend a heart attack",
         uploader_id: 4,
         likes: 10000000000,
         dislikes: 999,
         },
      2: {
         id: 2,
         url: "bootube.com/scaryvideo2",
         title: "Giant Spider on my Ceiling",
         description: "I'm going to burn my house down",
         uploader_id: 17,
         likes: 4,
         dislikes: 42069
         },
      },
  comments: { 
       1: {
          id: 1,
          body: "I hate you, I have to go to therapy after seeing that spider, I can no longer live in homes with ceilings.",
          video_id: 2,
          author_id: 4,
          },
       2: { 
          id: 2, 
          body: "Can I live with you? :(",
          video_id: 2,
          author_id: 17,
          parent_comment_id: 1
          },
        },
     users: {
      4: {
         id: 4,
         username: "lord_lakhte",
         subscribers: 4201938571873,
    },
     17: {
        id: 17,
        username: "dane_the_mane",
        subscribers: 6,
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false,
  },
  errors: {
    login: ["Incorrect username or password"],
    videoUploadError: ["Video can't exceed 42069 hours long"],
  },
  session: { id: 4 }
}
```