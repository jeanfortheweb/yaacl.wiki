In [How YAACL Works](https://github.com/jeanfortheweb/yaacl/wiki/How-YAACL-Works), we've learned about the system that YAACL uses. With this knowledge, we can now make use of it's API.

The YAACL API is completely based on async/await, so we can write some neat code instead of callback hells.

For this examples we make use of the pseudo code we have written in [How YAACL Works](https://github.com/jeanfortheweb/yaacl/wiki/How-YAACL-Works) so everything makes a little bit more sense.

Let's say there is some code in you application that will create a blog post. But first we need to know if the current user has the rights to do so. For this, we define a pseudo module that covers our missing dependencies:

```ts
// src/application.ts
import { User, BlogPost } from './models';
import { ObjectIdentity } from '@yaacl/core';

export const getCurrentUser = (): User => { // ... }

export const save = async (blogPost: BlogPost): Promise<any> => { // ... }
export const update = async (blogPost: BlogPost): Promise<any> => { // ... }
export const remove = async (blogPost: BlogPost): Promise<any> => { // ... }
```

Pretty straight forward. Just a couple of pseudo methods that represent some application flow.

Now our code that will run when a blog post should be created:

```ts
// src/actions.ts
import { getCurrentUser, save } from './application';
import { BlogPost } from './models';
import yaacl from './yaacl';
import { BLOG_WRITER_PRIVILEGES } from './constants';

export const createBlogPost = async (blogPost: BlogPost) => {
	const user = getCurrentUser();
	const granted = await yaacl.granted(user, BlogPost.Identity, BLOG_WRITER_PRIVILEGES);
	
	if(granted === false){
		throw new Error('Not allowed');
	}
	
	await save(blogPost);
}
```

So what we do here? Somewhere a request has been made to create a certain blog post. But first we want to make sure that the current user, who is also a **SecurityIdentity** has the right to do so. For this we call the **granted** method of YAACL, passing in the user, the **static object identity** of the blog post and the privileges we want to check. If this call return false, the user lacks the rights to create a blog post and we throw an expection.