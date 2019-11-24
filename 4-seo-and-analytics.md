# SEO and analytics

## SEO

Create a service

```
ng g s core/services/seo/seo
```

```
import { Injectable } from '@angular/core';
import { Meta, Title } from '@angular/platform-browser';
import { NavigationEnd } from '@angular/router';

import { environment } from 'src/environments/environment';
import { METADATA, METADATA_PAGES } from 'src/environments/metadata';

export interface ISeo {
  title: string;
  description: string;
  slug: string;
  image?: string;
  keywords?: string;
}

@Injectable({
  providedIn: 'root'
})
export class SeoService {
  constructor(private meta: Meta, private title: Title) {}

  public setSeoHeaders(event: NavigationEnd): void {
    this.generateTag(this.getSeoData(event.url));
  }

  private generateTag(config?: ISeo): void {
    config = {
      title: METADATA.TITLE,
      description: METADATA.DESCRIPTION,
      image: METADATA.IMAGE,
      keywords: METADATA.KEYWORDS,
      slug: METADATA.SLUG,
      ...config
    };

    this.title.setTitle(config.title);

    this.meta.updateTag({ name: 'author', content: METADATA.AUTHOR });
    this.meta.updateTag({ name: 'description', content: config.description });
    this.meta.updateTag({ name: 'keywords', content: config.keywords });

    this.meta.updateTag({ name: 'twitter:card', content: 'summary' });
    this.meta.updateTag({ name: 'twitter:side', content: METADATA.TWITTER });
    this.meta.updateTag({ name: 'twitter:title', content: config.title });
    this.meta.updateTag({
      name: 'twitter:description',
      content: config.description
    });
    this.meta.updateTag({ name: 'twitter:image', content: config.image });

    this.meta.updateTag({ name: 'og:type', content: 'article' });
    this.meta.updateTag({ name: 'og:side_name', content: METADATA.SITE });
    this.meta.updateTag({ name: 'og:title', content: config.title });
    this.meta.updateTag({
      name: 'og:description',
      content: config.description
    });
    this.meta.updateTag({ name: 'og:image', content: config.image });
    this.meta.updateTag({
      name: 'og:url',
      content: `${environment.domain}/${config.slug}`
    });
  }

  private getSeoData(url: string): ISeo {
    const data = METADATA_PAGES;
    return data.find(d => d.slug === url);
  }
}

```

## Analytics


add this code in the index.html inside the header

```
<script>
    window.dataLayer = window.dataLayer || [];
    function gtag() { dataLayer.push(arguments); }
    gtag('js', new Date());
  </script>
```

Create a service

```
ng g s core/services/google-analytics/google-analytics
```


Add this code

```
import { Injectable, Inject, PLATFORM_ID } from '@angular/core';
import { NavigationEnd } from '@angular/router';
import { isPlatformBrowser } from '@angular/common';

import { environment } from 'src/environments/environment';

declare var gtag;

@Injectable({
  providedIn: 'root'
})
export class GoogleAnalyticsService {
  constructor(@Inject(PLATFORM_ID) private platformId: any) {
    this.initAnalytics();
  }

  private initAnalytics(): void {
    if (isPlatformBrowser(this.platformId)) {
      const script = document.createElement('script');
      script.async = true;
      script.src =
        'https://www.googletagmanager.com/gtag/js?id=' +
        environment.googleAnalyticsId;
      document.head.prepend(script);
    }
  }

  public setGoogleAnalytics(event: NavigationEnd): void {
    if (isPlatformBrowser(this.platformId) && environment.googleAnalyticsId) {
      gtag('config', environment.googleAnalyticsId, {
        page_path: event.urlAfterRedirects
      });
    }
  }
}

```

create a file into de folder environments named metadata.ts

```
export const METADATA = {
  TITLE: 'Madness Goods',
  DESCRIPTION: 'Madness website',
  SLUG: '',
  IMAGE: '',
  KEYWORDS: 'madness, goods',
  AUTHOR: 'Mario Malagon',
  TWITTER: '@madnessgoods',
  SITE: 'In Madness',
  DOMAIN: 'inmadness.com'
};

export const METADATA_PAGES = [
  {
    title: 'Home title AMAZING',
    description: 'Madness goods test web site for testing new tech',
    slug: '/home'
  },
  {
    title: 'Contact title INCREDIBLE',
    description: 'Description contact.',
    slug: '/contact'
  },
  {
    title: 'Projects title MADNESS',
    description: 'Description projects.',
    slug: '/projects'
  }
];


```

## Connect SEO and Analytics into the app

In the app.component.ts add

```
setRouterEvents(): void {
    const navEndEvents$ = this.router.events.pipe(
      filter(event => event instanceof NavigationEnd),
      tap((event: NavigationEnd) => this.seoService.setSeoHeaders(event)),
      tap((event: NavigationEnd) =>
        this.googleAnalyticsService.setGoogleAnalytics(event)
      )
    );

    navEndEvents$.subscribe();
  }
```

Called setRouterEvents into the constructor

Finally add in develop

```
{
  ...
  title: 'in madness ;P',
  domain: 'inmadness.com',
  googleAnalyticsId: 'XXXXXXXX'
}
```