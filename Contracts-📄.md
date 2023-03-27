# Interfaces
***
Posts
```
export interface IPosts {
  posts?: IPost[] | null | undefined;
}
```

***
Post
```
export interface IPost {
  postID: string;
  createdBy: string;
  ownedBy: string | null | undefined;
  createdAt?: Timestamp | null | undefined;
  content?: string | null | undefined;
  hashtag?: Hashtag | null |undefined;
  caption? : string | null | undefined;
  totalTime? : number | null | undefined;
  ownerGainedTime?: number | null | undefined;
  listing? : number | null | undefined;
}
```

***
Hashtag Enum
```
export enum Hashtag {
  NATURE = '#nature',
  FUNNY = '#funny',
  OPINION = '#opinion',
  MUSIC = '#music',
  SPORTS = '#sports',
  FOOD = '#food',
  OTHER = '#other',
}
```
# Request and responses

***
Create Post
```
Request : ICreatePostRequest { post : IPost }

Response : ICreatePostResponse { post : IPost }
```

***
Like Post
```
Request : ILikePostRequest { post : IPost }

Response : ILikePostResponse { post : IPost }
```

***
Buy Post
```
Request : IBuyPostRequest { post : IPost }

Response : IBuyPostResponse { post : IPost }
```

***
Get Post
```
Request : IGetPostRequest { post : IPost }

Response : IGetResponse { post : IPost }
```

***
Comment on Post
```
Request : ICommentOnPostRequest { comment : IComment }

Response : ICommentOnPostResponse { comment : IComment }
```

# Commands

***
Create Post
```
Command : CreatePostCommand constructor( request : ICreatePostRequest)
```

***
Buy Post
```
Command : BuyPostCommand constructor( request : IBuyPostRequest)
```

***
Like Post
```
Command : LikePostCommand constructor( request : ILikePostRequest)
```

***
Comment on Post
```
Command : CommentOnPostCommand constructor( request : ICommentOnPostRequest)
```

***
Get Post
```
Command : GetPostCommand constructor( request : IGetPostRequest),
Command : GetPostByHashtag constructor( hashtag : Hashtag)
```
