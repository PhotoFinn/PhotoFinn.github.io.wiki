Here's a quick lesson about a trick called "templating."

In [Jekyll](https://jekyllrb.com/docs/pages/), which is a tool that GitHub pages will automatically use for you, there's a trick called "templating" (many other website tools have their own, different versions of templating; so if you're ever googling it, use "jekyll templating"). Templating makes it easier to cut down on repetitive code.

Let's take a look at your [about](https://github.com/PhotoFinn/PhotoFinn.github.io/blob/master/about.html) page:
```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8"/>
        <title>About Finn</title>
    </head>
    <body>
        <p>
            Hello, I do photos!
        </p>
    </body>
</html>
```

And now your [index](https://github.com/PhotoFinn/PhotoFinn.github.io/blob/master/index.html) page (I've fixed a few small problems here; check out this [link](https://github.com/PhotoFinn/PhotoFinn.github.io/pulls/1) to see what and use these changes in your site — please review and merge that in before continuing):
```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8"/>
        <title>Here's the title!</title>
    </head>
    <body>
        <h1>
            Photos:
        </h1>
        <img src="images/YDS.jpg"/>
        <img src="images/sunset.jpg"/>
        <a href="/about.html">About Me</a>
        <a href="https://willft.io/">Will's Site</a>
        <p>
            Hello, World!
        </p>
        <p>
            We're going to make this into a real site pretty soon.
        </p>
    </body>
</html>
```

Note that there's a similar structure here! It looks like this:

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8"/>
        <title>
            Here's where the title of the page goes.
        </title>
    </head>
    <body>
        Here's where the content of the page goes.
    </body>
</html>
```

The only differences between the pages are (1) what the title of the page is (the text on the tab bar of your browser); and (2) the content of the page (what you see in the main page). This is exactly the problem that templating solves. It allows you  to write the general structure of a page, then in each "page" file, just write the content.

So how do we do that? We go to the `_layouts` folder and create a file which will be our template. I'm going to call our template `base.html`. I've created an empty file for you at [`_layouts/base.html`](https://github.com/PhotoFinn/PhotoFinn.github.io/blob/master/_layouts/base.html). Edit that and paste this in:

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8"/>
        <title>{{page.title}}</title>
    </head>
    <body>
        {{content}}
    </body>
</html>
```

As you can see, I've replaced the "content" with `{{content}}` — which is a way of telling Jekyll "please replace this with my actual content." And I've replaced the title with `{{page.title}}`.

So let's edit our `about.html` to use this trick:

```html
---
layout: base
title: About Finn
---
<p>
    Hello, I do photos!
</p>
```

As you can see, I've replaced all of the repetitive stuff with
```
---
layout: base
title: About Finn
---
```

In Jekyll, the `---` lines and the stuff between them (which must appear as the first lines of the file) are called "frontmatter." And what remains after that is just the content, which is still HTML.

So what's frontmatter?

The frontmatter is a set of instructions for the Jekyll templating tool to fix up our specific pages, like `about.html`.

Here we say "please use the `base.html` file in our `_layouts` folder as our template." And "please set `page.title` to be `About Finn`." As you can probably tell, anything in the frontmatter will be under `page` when used in a template. So
```
---
layout: myspecialtemplate
foo: Bar
monkey: Banana
---
```
would allow `myspecialtemplate.html` to use `{{page.foo}}` and `{{page.monkey}}`. This can be useful sometimes, like in the case of the `title`.

Now try and apply this to `index.html` and let me know when you're done! I'll check your work. Also let me know if you run into any problems or if this is confusing.
