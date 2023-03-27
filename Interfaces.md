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
**
Request
``

```