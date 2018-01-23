In [How YAACL Works](https://github.com/jeanfortheweb/yaacl/wiki/How-YAACL-Works), we've learned about the system that YAACL uses. With this knowledge, we can now make use of it's API.

The YAACL API is completely based on async/await, so we can write some neat code instead of callback hells.

## Preparation

For this examples we make use of the pseudo code we have written in [How YAACL Works](https://github.com/jeanfortheweb/yaacl/wiki/How-YAACL-Works) so everything makes a little bit more sense. We also add a little bit more pseudo code to cover our missing dependecies:

```ts
// src/application.ts
import { User, BlogPost } from './models';

export const getCurrentUser = (): User => { // ... }

export const save = async (model: BlogPost | User): Promise<any> => { // ... }
export const update = async (model: BlogPost | User): Promise<any> => { // ... }
export const remove = async (model: BlogPost | User): Promise<any> => { // ... }
```

Pretty straight forward. Just a couple of pseudo methods that represent some application flow.

## Setting Privileges

Before we can check any privileges we first have to grant those so someone, so let's create some pseudo action that could be called by some interface to update the privileges for a user against blog posts:

```ts
// src/actions.ts
import { User, BlogPost } from './models';
import yaacl from './yaacl';
import { BLOG_WRITER_PRIVILEGES } from './constants';

export const promoteUser = async (user: User) => {
	await yaccl.grant(user, BlogPost.Identity, BLOG_WRITER_PRIVILEGES);
}
```

So we've written a neat little function which, when called with a user, will give this user the **BLOG\_WRITER\_PRIVILEGES** on the **BlogPost** type itself. In a real world application, of course, you would have some other check here to make sure that the current user has the privilege to set privileges. Privilegeception!

## Checking Privileges

Now that we could have users which are allowed to create blog posts, we can write a pseudo action to create one of those. Let's extend our actions file:

```ts
// src/actions.ts
// ...

export const createBlogPost = async (blogPost: BlogPost) => {
	const user = getCurrentUser();
	const granted = await yaacl.granted(user, BlogPost.Identity, Privileges.CREATE);
	
	if(granted === false){
		throw new Error('Not allowed');
	}
	
	await save(blogPost);
	await yaacl.grant(user, blogPost, Privileges.REMOVE);
}

// ...
```

So what we do here? Somewhere a request has been made to create a certain blog post. But first we want to make sure that the current user, who is also a **SecurityIdentity** has the right to do so. For this we call the **granted** method of YAACL, passing in the user, the **static object identity** of the blog post and the privileges we want to check. 

If this call return false, the user lacks the rights to create a blog post and we throw an expection. 

If the call on the other hand returns true, we are good to go and save the blog post. Now that the blog post is saved, it should have an id. Let's make use of it and store some privileges on that blog post instance. Since the user has created this blog post, he should have the right to remove it.

Oh no, some of our bloggers wrote some bad stuff about YAACL. Let's create an action to delete blog posts, as long as we have the right to do so:

```ts
// src/actions.ts
// ...

export const removeBlogPost = async(blogPost: BlogPost) => {
	const user = getCurrentUser();
	const grantedOnInstance = await yaacl.granted(user, blogPost, Privileges.REMOVE);
	const grantedOnType = await yaacl.granted(
		user, BlogPost.Identity, Privileges.REMOVE
	);
	
	if(!grantedOnInstance && !grantedOnType) {
		throw new Error('Not allowed');
	}
	
	await yaacl.delete(blogPost);
	await remove(blogPost);
}

// ...
```

This code looks very similar to **createBlogPost**, but yet a little different. Instead of just checking the privileges on the instance, we also check them of the **static object identity** of the blog post too. Why? The current user may lack privileges on the instance, but may have privileges to delete blog posts in general, like an admin. If our check succeeds we first call **delete** on the yaacl API to remove any persisted privileges for the given blog post. Well, you don't have to, since the blog post will not exist anymore, but let's be clean. Calling **delete** with just an **ObjectIdentity** will delete every relation to it. 

## Revoking Privileges

Now that we have removed that nasty blog post, let's also remove the authors rights, since it was really bad writing he did:

```ts
// src/actions.ts
// ...

export const discreditUser = async(user: User) => {
	await yaacl.deny(user, BlogPost.Identity, BLOG_WRITER_PRIVILEGES);
	
// ...
}
```

There you go you scum! By calling **deny** with the user and **static object identity* of the blog post type on the YAACL api we remove the privileges we just have given away so proudful. In a real world application we would also find all blog posts written by this user and remove the privileges on those instances too.

## Summary

And here again all our example pseudo code we've created and used:

```ts
// src/models/User.ts
import { SecurityIdentity } from '@yaacl/core';

class User implements SecurityIdentity {
	public id: Number;
	public username: String;
	public email: String;
	
	public getSecurityId() {
		return `user:${this.id`
	}
}
```

```ts
// src/models/BlogPost.ts
import { ObjectIdentity } from '@yaacl/core'
import User from './User';

class BlogPost implements ObjectIdentity {
	public static readonly Identity: ObjectIdentity = {
		getObjectId: () => 'BlogPost',
	};
	
	public id: Number;
	public author: User;
	public title: string;
	public contents: string;
	
	public getObjectId() {
		return `blogPost:${this.id}`;
	}
}
```

```ts
// src/constants.ts
import { Privileges } from '@yaacl/core';

export const BLOG_WRITER_PRIVILEGES = 
	| Privileges.CREATE 
	| Privileges.READ 
	| Privileges.WRITE;

export const BLOG_ADMIN_PRIVILEGES = 
	| BLOG_WRITER_PRIVILEGES | Privileges.REMOVE;
```

```ts
// src/yaacl.ts
import { create as createYaacl } from '@yaacl/core';
import { create as createMemoryAdapter } from '@yaacl/memory-adapter';

export const yaacl = createYaacl(createMemoryAdapter());
```

```ts
// src/application.ts
import { User, BlogPost } from './models';

export const getCurrentUser = (): User => { // ... }

export const save = async (model: BlogPost | User): Promise<any> => { // ... }
export const update = async (model: BlogPost | User): Promise<any> => { // ... }
export const remove = async (model: BlogPost | User): Promise<any> => { // ... }
```

```ts
// src/actions.ts
import { getCurrentUser, save } from './application';
import { User, BlogPost } from './models';
import { Privileges } from '@yaccl/core';
import yaacl from './yaacl';
import { BLOG_WRITER_PRIVILEGES } from './constants';

export const promoteUser = async (user: User) => {
	await yaccl.grant(user, BlogPost.Identity, BLOG_WRITER_PRIVILEGES);
	
export const discreditUser = async(user: User) => {
	await yaacl.deny(user, BlogPost.Identity, BLOG_WRITER_PRIVILEGES);
}
	
export const createBlogPost = async (blogPost: BlogPost) => {
	const user = getCurrentUser();
	const granted = await yaacl.granted(
		user, BlogPost.Identity, Privileges.CREATE
	);
	
	if(granted === false){
		throw new Error('Not allowed');
	}
	
	await save(blogPost);
	await yaacl.grant(user, blogPost, Privileges.REMOVE);
}

export const removeBlogPost = async(blogPost: BlogPost) => {
	const user = getCurrentUser();
	const grantedOnInstance = await yaacl.granted(
		user, blogPost, Privileges.REMOVE
	);
	
	const grantedOnType = await yaacl.granted(
		user, BlogPost.Identity, Privileges.REMOVE
	);
	
	if(!grantedOnInstance && !grantedOnType) {
		throw new Error('Not allowed');
	}
	
	await yaacl.delete(blogPost);
	await remove(blogPost);
}
```
