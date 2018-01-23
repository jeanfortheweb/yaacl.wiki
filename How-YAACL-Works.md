In YAACL, we divide things into three categories:

* Security identities (Objects like authenticated users, roles...)
* Object identities (Objects like blog posts, pages...)
* Privileges (Individual access rights)

YAACL basicly just binds certain privileges onto a security identity <-> object identity relation.

Since YAACL defines both, security identites and object identities in an abstract way, anything you provide could fulfill these roles.

To store these relations somewhere, YAACL makes use of so called adapters. These are objects that are able to store, retrieve and delete those relations.

## Security Identities

Security identities are anything that can take actions which require authorization. Therefore, a logged in user may be one of those security identities.

In YAACL, a security identity can be represented by any object that fulfills the **SecurityIdentity** interface:

```ts
interface SecurityIdentity {
  getSecurityId: () => string;
}
```

So every security identity object just have to implement a single method called **getSecurityId**. This method should return a string which identifies the object in a unique way. Let's say you have an User class somewhere in your application which can be loaded in some way, you could implement this interface like:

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

Would the loaded user instance be someone with the id 183, **getSecurityId** would return **user:183**. Therefore, this security identity could be uniquely identified. Perfect for YAACL.

## Object Identities

Object identities are very similiar to security identities as they define an interface which you have to fulfill:

```ts
interface ObjectIdentity {
  getObjectId: () => string;
}
```

Again we just have to provide a single method, this time it's called **getObjectId**. This is very important because it means that an object could be both at the same time (like an object that represent a role).

Let's say we have a model class somewhere in our application that represents a blog post, then we could implement this interface like:

```ts
// src/models/BlogPost.ts
import { ObjectIdentity } from '@yaacl/core'
import User from './User';

class BlogPost implements ObjectIdentity {
	public id: Number;
	public author: User;
	public title: string;
	public contents: string;
	
	public getObjectId() {
		return `blogPost:${this.id}`;
	}
}
```

If we would've loaded a blog post with the id 8932, **getObjectIdentity** would return **blogPost:8932**.
Yet again we can identify an object in a unique way, and yet again exacly what YAACL needs.

But there is more. Imagine that, later on, you would like to control access on blog posts not only on each individual blog post, but also on the blog post type in general? When a blog post does not exist yet, there is no id for it, but you still want to figure out if the security identity has the right to create one.

There is a pretty simple pattern for this: We just create a **static object identity** or **type identity** for it:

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

Whoa, what happened here? We used the **ObjectIdentity** interface again to define an inline static property fulfilling it. You don't have to write classes the fulfill the contract as long as the method is defined. We could define this **static object identity** as seperate class or object and name it something like **BlogPostIdentity**, this is totally up to you.

Later on, whenever you want to check the privileges for a certain blog post instance, you will use this instance of it. But when you want to check the privileges on the blog post type itself, you will use BlogPost.Identity.

## Privileges

Privileges in YAACL are represented by a simple bitmask. While that could be any valid bitmask you'd like to use, YAACL already comes up with one that should cover most of your use cases:

```ts
enum Privileges {
  NONE = 0,
  READ = 1,
  WRITE = 2,
  CREATE = 4,
  REMOVE = 8,
  ALL = READ | WRITE | CREATE | REMOVE,
}
```

Since we are using bitmasks, we can mix and match them as we want later on and even use them as "virtual roles", like:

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

## Adapters

Adapters are the persistence layer in YAACL. They store, retrieve and delete relations that you define through YAACL.

There are already predefined adapters like **@yaacl/memory-adapter** and **@yaacl/mongoose-adapter** but they can also be written from scratch without much sweat. To see how you can implement adapters yourself, check out this [chapter](./Authoring-Adapters).

Beside of these informations there is not much to it. Adapters may or may not require options to run properly, but the memory adapter for example runs just out of the box. All you have to do is to provide the adapter when you create a YAACL instance:

```ts
// src/create-yaacl.ts
import { create as createYaacl } from '@yaacl/core';
import { create as createMemoryAdapter } from '@yaacl/memory-adapter';

export const yaacl = createYaacl(createMemoryAdapter());
```

The exported yaacl instance is now ready to use.

## Bringing it all together

Now that we know how YAACL works, we can [start using it's API](https://github.com/jeanfortheweb/yaacl/wiki/Using-YAACL)