Single-page applications have two main URL schemes:
Hash-Based and Push-State - LiteJS supports both.

 - Hash-Based URLs works everywhere out of the box.
 - Push-State URLs are "cleaner" as there are one symbol less,
   but need a [modern browser](https://caniuse.com/#search=pushstate)
   and a minimal [setup](#setup-push-state-urls).

> Hash URL: https://example.com/#about/cookies  
> Push URL: https://example.com/about/cookies

Writing code is same for both schemes
and when `history.pushState()` is not supported in browser,
Push-State URLs fallbacks to Hash-Based URLs.


## Setup Push-State URLs

You have to complete two steps.


### 1. Add `base` tag with your app root to `html` file

```diff
diff --git a/ui/dev.html b/ui/dev.html
index 9baebc7..c59a167 100644
--- a/ui/dev.html
+++ b/ui/dev.html
@@ -77,8 +77,8 @@ but you'll need the mime-type to work in older browsers and IE11.
                <meta name="msapplication-tooltip" content="App">
                <title>App</title>
+               <base href="/">
 
```


### 2. Modify your backend to respond with `html' file

With nginx server, change the location block to:

```nginxconf
location ^~ / {
    try_files $uri /index.html;
}
```

With Apache server create a .htaccess file:

```htaccess
<ifModule mod_rewrite.c>
  Options +FollowSymLinks
  IndexIgnore */*
  RewriteEngine On
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteRule (.*) index.html
</ifModule>
```



