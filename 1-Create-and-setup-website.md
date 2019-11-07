## Create the app ##

Build a new app. (I prefer to setup with some flags)

```
#!bash

ng new <YOUR_PROJECT_NAME> -s -S --routing --style=styl
```

Get inside de folder that has been created


```
#!bash
cd <YOUR_PROJECT_NAME>

```

Inside the src folder create a `sitemap.xml`

```
#!bash
touch src/sitemap.xml

```

Inside the src folder create a `robots.txt`
```
#!bash
nano src/robots.txt

```

```
User-agent: * 
Disallow:

```

Inset in angular.json

```

"assets": [
              "src/favicon.ico",
              "src/assets",
              "src/robots.txt",
              "src/sitemap.xml",
            ],

```

Add in the index.html, in the header

```
<meta name="robots" content="index,follow"/>
```

Add in the index.html, in de body

```
<script type="application/ld+json">
{
  "@context": "http://schema.org",
  "@type": "WebPage",
  "name": "<PAGE_NAME>",
  "description": "<PAGE_DESCRIPTION>",
  "publisher": {
    "@type": "ProfilePage",
    "name": "<PAGE_NAME>"
  }
}
</script>

```