## _For post interface_
### post.state.ts:
```
import { State, Action, StateContext } from '@ngxs/store';
import { IPost } from '@mp/api/profiles/util';
import { PostApi } from './post.api';

export enum Hashtag {
    NATURE = '#nature',
    FUNNY = '#funny',
    OPINION = '#opinion',
    MUSIC = '#music',
    SPORTS = '#sports',
    FOOD = '#food',
  }

/**
 * @brief Action for fetching a random post
 */
export class FetchRandomPost {
  static readonly type = '[Post] Fetch Random Post';
}

/**
 * @brief Action for fetching posts for the trending page
 */
export class FetchTrendingPosts {
    static readonly type = '[Post] Fetch Trending Posts';
  }

/**
 * @brief Action for searching posts by hashtag
 */
export class SearchPostsByHashtag {
    static readonly type = '[Post] Search Posts By Hashtag';
    constructor(public hashtag: Hashtag) {}
}

/**
 * @brief Action for fetching posts created by a user
 */
export class FetchPostsByUser {
    static readonly type = '[Post] Fetch Posts By User';
    constructor(public userId: string) {}
}

/**
 * @brief Action for fetching posts owned by a user
 */
export class FetchPortfolioPostsByUser {
    static readonly type = '[Post] Fetch Portfolio Posts By User';
    constructor(public userId: string) {}
}
  


@State<IPost[]>({
  name: 'posts',
  defaults: [],
})
export class PostState {
  constructor(private postApi: PostApi) {}

  /**
   * @brief Action handler for fetching a random post
   * @param ctx State context for managing the state of posts
   */
    @Action(FetchRandomPost)
        async fetchRandomPost(ctx: StateContext<IPost[]>) {
        const randomPost = await this.postApi.getRandomPost();
        const currentPosts = ctx.getState();
        ctx.setState([...currentPosts, randomPost]);
    }

  /**
   * @brief Action handler for fetching trending posts
   * @param ctx State context for managing the state of posts
   */
    @Action(FetchTrendingPosts)
        async fetchTrendingPosts(ctx: StateContext<IPost[]>) {
        const trendingPosts = await this.postApi.getTrendingPosts();
        ctx.setState(trendingPosts);
    }

   /**
    * @brief Action handler for searching posts by hashtag
    * @param ctx State context for managing the state of posts
    * @param action Action instance containing the hashtag to search for
    */

    @Action(SearchPostsByHashtag)
        async searchPostsByHashtag(ctx: StateContext<IPost[]>, action: SearchPostsByHashtag) {
        const hashtag = action.hashtag;
        const searchResults = await this.postApi.searchPostsByHashtag(hashtag);
        ctx.setState(searchResults);
    }

   /**
    * @brief Action handler for fetching posts created by a user
    * @param ctx State context for managing the state of posts
    * @param action Action instance containing the user ID
    */
    @Action(FetchPostsByUser)
        async fetchPostsByUser(ctx: StateContext<IPost[]>, action: FetchPostsByUser) {
        const userId = action.userId;
        const userPosts = await this.postApi.getPostsByUser(userId);
        ctx.setState(userPosts);
    }

   /**
    * @brief Action handler for fetching posts owned by a user
    * @param ctx State context for managing the state of posts
    * @param action Action instance containing the user ID
    */
    @Action(FetchPortfolioPostsByUser)
        async fetchPortfolioPostsByUser(ctx: StateContext<IPost[]>, action: FetchPortfolioPostsByUser) {
        const userId = action.userId;
        const portfolioPosts = await this.postApi.getPortfolioPostsByUser(userId);
        ctx.setState(portfolioPosts);
    }

}

```

### post.api.ts:
```
import { Injectable } from '@angular/core';
import { doc, docData, Firestore } from '@angular/fire/firestore';
import { Functions, httpsCallable } from '@angular/fire/functions';
import { IPost, Hashtag } from '@mp/api/profiles/util';

@Injectable()
export class PostApi {
  constructor(
    private readonly firestore: Firestore,
    private readonly functions: Functions
  ) {}

    /**
    * @brief Create a new post
    * @param payload IPost object containing the post details
    * @return Promise that resolves to an object containing the unique identifier of the created post
    */

    async createPost(payload: IPost) {
    return await httpsCallable<IPost, { postId: string }>(
        this.functions,
        'createPost'
        )(payload);
    }

    /**
    * Retrieve a random post
    * @returns IPost object containing the post details
    */
    async getRandomPost() {
        return await httpsCallable<void, IPost>(
        this.functions,
        'getRandomPost'
        )();
    }

    /**
    * @brief Retrieve posts for the trending page
    * @return Promise that resolves to an array of IPost objects containing the post details
    */
    async getTrendingPosts(): Promise<IPost[]> {
        const trendingPostsQuerySnapshot = await this.firestore
        .collection<IPost>('posts')
        .orderBy('totalTime', 'desc')
        .limit(10)
        .get();
        return trendingPostsQuerySnapshot.docs.map((doc) => doc.data() as IPost);
    }

    /**
    * @brief Retrieve posts via search parameter (hashtag)
    * @param hashtag Hashtag to filter the posts
    * @return Promise that resolves to an array of IPost objects containing the post details
    */
    async searchPostsByHashtag(hashtag: Hashtag): Promise<IPost[]> {
        const hashtagPostsQuerySnapshot = await this.firestore
        .collection<IPost>('posts')
        .where('hashtag', '==', hashtag)
        .get();
        return hashtagPostsQuerySnapshot.docs.map((doc) => doc.data() as IPost);
    }

    /**
    * @brief Retrieve posts of a user's profile
    * @param userId User ID to filter the posts
    * @return Promise that resolves to an array of IPost objects containing the post details
    */
    async getPostsByUser(userId: string): Promise<IPost[]> {
        const userPostsQuerySnapshot = await this.firestore
        .collection<IPost>('posts')
        .where('createdBy', '==', userId)
        .get();
        return userPostsQuerySnapshot.docs.map((doc) => doc.data() as IPost);
    }

    /**
    * @brief Retrieve posts of a user's portfolio
    * @param userId User ID to filter the posts
    * @return Promise that resolves to an array of IPost objects containing the post details
    */
    async getPortfolioPostsByUser(userId: string): Promise<IPost[]> {
        const portfolioPostsQuerySnapshot = await this.firestore
        .collection<IPost>('posts')
        .where('ownedBy', '==', userId)
        .get();
        return portfolioPostsQuerySnapshot.docs.map((doc) => doc.data() as IPost);
    }
}
```
Just a draft :)