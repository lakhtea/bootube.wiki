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
         },
      2: {
         id: 2,
         url: "bootube.com/scaryvideo2",
         title: "Giant Spider on my Ceiling",
         description: "I'm going to burn my house down",
         uploader_id: 17,
         },
      },
     users: {
      4: {
         id: 4,
         username: "lord_lakhte",
    },
     17: {
        id: 17,
        username: "dane_the_mane",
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