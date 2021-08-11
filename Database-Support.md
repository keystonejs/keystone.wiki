MongoDB


***


**Joseph Tan**
Hi guys,
I'm trying to generate a new app in Keystone 6. I wanted to use my created mongodb.
I'm trying to put `mongodb+srv://......` in  What database url should we use? But it says The database url must start with postgres://. How can I use my mongodb+srv://.... ?
Thanks. (edited) 

**Neil Oliver**
Mongodb is not yet supported, but the team are working on it and hopefully it is not too far away. You can follow the progress here: https://github.com/keystonejs/keystone/pull/6102

**Joseph Tan**
@Neil Oliver Thanks. So I'll use Keystone 5 instead?

**Neil Oliver**
I believe (although i am not 100%) that Keystone 5 also uses the Prisma connector which is the block to using mongodb. If there is no specific reason to using mongodb you should use postgres. The decision over KS5 vs KS6 is covered really well on the keystone website

https://keystonejs.com/docs/guides/keystone-5-vs-keystone-6-preview

**Joseph Tan**
Thank you.

**Thomas Walker**
thanks for lending a hand @Neil Oliver

**Neil Oliver**
@timl has been amazing at keeping us in the loop with the mongodb progress that it's the least I can do

**Tim Leslie**
We're staying in touch with the Prisma devs, and they're working on the migration support for MongoDB that we need, so we'll keep you posted when we have a more tangible update on that work :+1: