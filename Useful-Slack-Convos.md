# Kay Lovalace - tests

**Kay Lovelace [12:01 PM]**
Hi all! I'm taking a look some acebook codebases today — so I thought I'd message.

Loving all your feature tests! Good test coverage is crucial for a large software project, the sorts of which you will be working on in your future careers, and honing that skill is a really great move.

I'd spend some time looking at those curious 'missed lines' in your coverage report. Don't just pay attention to the headline number. For instance, `PostsController:19` tells me that there's a path through your project that is untested — where the post doesn't have a message and therefore isn't valid. This would be an important feature from a client perspective so this is excellent feedback for you to improve as developers.

I like the "Don't forget to run rubocop!" message — unfortunately it looks like someone forgot! But don't feel bad, one of the big findings about devops is that people always forget. That's why we have CI — add rubocop to your CI pipeline (just 1 line!) and you've instantly improved the way you work without having to worry.

Keep up the good work, and I hope you find the above feedback useful to become better prepared for your journey after the course :whale:

**Julian Ng [12:59 PM]**
Hi Kay - thanks for the feedback, that’s definitely super useful!
One thing we’ve been pondering is the lack of unit tests, and as you’ve not mentioned it above I’m assuming it’s not needed. My understanding for not needing it is because we’re not creating any classes which involve any of their own methods - they just exist to allow us to create/use/update data to/from the database. Further, we are using Rails and gems like Devise which are already heavily tested backend tools so we can create our app with confidence that this bit is covered sufficiently. 
Is my understanding here correct?

**Kay Lovelace [2:14 PM]**
You have a reasonable approach right now but it's possible you might need them at some future point.

To notice when that point comes I'd think about it at a higher level — what are unit tests for? What job do they do for us? Or, conversely: what are the weaknesses of feature tests? What can't they do for us?

Being able to have a conversation along those lines will be really useful when it comes to making similar decisions as a developer, and understanding the points your colleagues might make too.