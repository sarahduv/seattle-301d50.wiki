## What are EJS Partials?
We use partials when we are dealing with a chunk of reusable code that is used across multiple different views. We can even think of them as functions, since they make it much easier to maintain larger websites. Whenever you need to revise that block of code, you don't have to go into each location you use it, and instead you can go into the single file where you stored it.


## Example
If you use the same footer and nav bar throughout multiple pages, you can create partials for these parts.

## Steps:
1. Create a partials directory
2. Create a navbar.ejs
3. Create a footer.ejs

Now that they are defined, you can use them in your home.ejs and post.ejs templates. To include a partial in EJS you will use the following method:

You use <%- include( PARTIAL_FILE ) %> where the partial file is relative to the template you use it in. Using <%- %> allows you to output the unescaped content onto the page.