# Reference

## Fragment

`src/container/Fragment`

### Overview

The Fragment HOC (higher order component) should be used to render any types of CM-Fragments. It fetches the content from the Headless Server, identifies the needed presentational component and renders it, passing all the needed props to the component.

### Reference

The Fragment HOC may receive the following optional Props:

| Name         | Type | Description                                                   |
|--------------|------|---------------------------------------------------------------|
| id          | `string` | NumericalID or alias name of the CoreMedia content |
| show  | `string` | Type of the fragment to render |
| view | `string` | View type of the fragment to render |
| params       | `string` | stringified JSON object                                       |
| params.color | `string` | Key of the color object defined in the theme ("red", "blue", "turquoise", "yellow", "green" in the default theme) to set color scheme for the fragment |
| params.ctaShow | `boolean` | Flag to display a CTA in the fragment |
| params.ctaText | `string` | Label of the CTA<br>If set, a CTA will be displayed regardless of `ctaShow` |
| params.url | `string` | URL which the fragment and possibly the CTA should link to |

### Usage

Via custom HTML element `<cm-fragment>`:

```html
<cm-fragment data-id="home.hero" data-show="teaser" data-view="hero" data-params='{"color": "blue", "ctaShow": true, "url": "/caas.html"}'></cm-fragment>
```

Via `Fragment` HOC:

```javascript
<Fragment
	id='home.hero'
	show='teaser'
	view='hero'
	params={
		 {
			 color: 'blue',
			 ctaShow: true,
			 url: '/caas.html'
		 }
	}
/>
```

### Configuration

The file `src/container/Fragment/config.js` defines the configuration for the different fragment types.

```javascript
import * as Teaser from '../../components/bricks/CMTeasable';

/* ... */

const config = {
  teaser: {
    queryName: 'teasables',
    viewName: null,
    module: Teaser,
    createProps: ({ data, params }) => {
      const picture = data.picture || {};
      return {
        url: params.url ? params.url : data.teaserTarget.link,
        pictureLink: picture.link,
        pictureTitle: picture.title,
        pictureAlt: picture.alt,
        title: data.teaserTitle,
        text: data.teaserText,
        params: params,
      };
    },
  },
  /* ... */
};
```

The properties `queryName` and `viewName` are needed for the API call to the Headless Server. The property `module` links to the dedicated presentational components of the fragment. The method `createProps` derives the props for the dedicated presentational component from the result of the API call and the `params` prop of the HOC.

***

## Teaser

`src/components/bricks/CMTeaser`

### Overview

Teasers may include an optionally linked picture, an overlay and a Call-To-Action (CTA) button. They can be used with 3 different view types: Hero, Square and Wide. They all consist of the same content, but are meant for different purposes and therefore are styled individually.

### Reference

React components of the Hero Teaser may receive the following optional Props:

| Name         | Type | Description                                                   | Source                    |
|--------------|------|---------------------------------------------------------------|---------------------------|
| url          | `string` | URL which the Hero Teaser and possibly the CTA should link to | `params.url` (overriding) or CaaS API (`teaserTarget.link`) |
| pictureLink  | `string` | URI of the picture source                          | CaaS API (`picture.link`) |
| pictureTitle | `string` | `title` attribute of the picture                              | CaaS API (`picture.title`) |
| pictureAlt   | `string` | `alt` attribute of the picture                                | CaaS API (`picture.alt`) |
| title        | `string` | Overlay title                                                 | CaaS API (`teaserTitle`) |
| text         | `string` | Overlay text                                                  | CaaS API (`teaserText`) |
| params       | `Object` |                                        | `params` property of `Fragment` HOC |
| params.color | `string` | Key of the color object defined in the theme ("red", "blue", "turquoise", "yellow", "green" in the default theme) to set color scheme for the fragment | &nbsp; |
| params.ctaShow | `boolean` | Flag to display a CTA in the fragment | &nbsp; |
| params.ctaText | `string` | Label of the CTA<br>If set, a CTA will be displayed regardless of `ctaShow` | &nbsp; |
| params.url | `string` | URL which the Teaser and possibly the CTA should link to | &nbsp; |

### Usage

Via custom HTML element `<cm-fragment>`:

```html
<cm-fragment data-id="home.hero" data-show="teaser" data-view="hero" data-params='{"color": "blue", "ctaShow": true, "url": "/caas.html"}'></cm-fragment>
```

Via `Fragment` HOC:

```javascript
<Fragment
	id='home.hero'
	show='teaser'
	view='hero'
	params={
		 {
			 color: 'blue',
			 ctaShow: true,
			 url: '/caas.html'
		 }
	}
/>
```

### View types

#### Hero

`src/components/bricks/CMTeaser/Hero`

Desktop:

![Hero Teaser Desktop](images/hero_desktop.png)

Mobile:

![Hero Teaser Mobile](images/hero_mobile.png)

#### Square

`src/components/bricks/CMTeaser/Square`

Desktop:

![Square Teaser Desktop](images/square_desktop.png)

Mobile:

![Square Teaser Mobile](images/square_mobile.png)

#### Wide

`src/components/bricks/CMTeaser/Wide`

Desktop:

![Wide Teaser Desktop](images/wide_desktop.png)

Mobile:

![Wide Teaser Mobile](images/wide_mobile.png)

***

## Article

`src/components/bricks/CMArticle`

### Overview

Articles may include a title, an optionally linked picture, an abstract and Rich Text content. The HTML elements `<h1>`, `<h2>`, `<h3>`, `<p>` and `<img>` in the Rich Text content are being converted into React components by this component during runtime.
In the current release they may only be used with view type "Detail".

### Reference

A React component of the type Article may receive the following optional Props:

| Name         | Type | Description                                                   | Source                    |
|--------------|------|---------------------------------------------------------------|---------------------------|
| pictureLink  | `string` | URI of the picture source                          | CaaS API (`picture.link`) |
| pictureTitle | `string` | `title` attribute of the picture                              | CaaS API (`picture.title`) |
| pictureAlt   | `string` | `alt` attribute of the picture                                | CaaS API (`picture.alt`) |
| title        | `string` | Article title                                                 | CaaS API (`title`) |
| text         | `string` | Article text                                                  | CaaS API (`detailText`) |
| teaserText   | `string` | Abstract text                                                 | CaaS API (`teaserText`) |
| params       | `Object` |                                        												| `params` property of `Fragment` HOC |
| params.color | `string` | Key of the color object defined in the theme ("red", "blue", "turquoise", "yellow", "green" in the default theme) to set color scheme for the fragment | &nbsp; |

### Usage

Via custom HTML element `<cm-fragment>`:

```html
<cm-fragment data-id="caas.article" data-show="article" data-view="detail" data-params='{"color": "blue"}'></cm-fragment>
```

Via `Fragment` HOC:

```javascript
<Fragment
	id='caas.article'
	show='article'
	view='detail'
	params={
		 {
			 color: 'blue'
		 }
	}
/>
```

### View types

#### Detail

`src/components/bricks/CMArticle/Detail`

Desktop:

![Detail Article Desktop](images/article_desktop.png)

Mobile:

![Detail Article Mobile](images/article_mobile.png)

***

## Shoppable Video

`src/components/bricks/CMShoppableVideo`

### Overview

Shoppable Videos may include a video, an optional poster image and related products. The latter are displayed in a thumbnail bar below the video and highlighted during playback of the video according to the timeline.
In the current release they may only be used with view type "Teaser".

### Reference

A React component of the type Shoppable Video may receive the following optional Props:

link: PropTypes.string.isRequired,
autoplay: PropTypes.bool,
loop: PropTypes.bool,
muted: PropTypes.bool,
controls: PropTypes.bool,
pictureLink: PropTypes.string,
pictureTitle: PropTypes.string,
pictureAlt: PropTypes.string,
timeLine: PropTypes.object,


| Name         | Type | Description                                                   | Source                    |
|--------------|------|---------------------------------------------------------------|---------------------------|
| link  | `string` | URI of the video source                          | CaaS API (`link`) |
| title        | `string` | Shoppable Video title                                                 | CaaS API (`teaserTitle`) |
| autoplay  | `boolean` | Flag to                           | CaaS API (`link`) |
| pictureLink  | `string` | URI of the poster image source                          | CaaS API (`picture.link`) |
| pictureTitle | `string` | `title` attribute of the poster image                              | CaaS API (`picture.title`) |
| pictureAlt   | `string` | `alt` attribute of the poster image                                | CaaS API (`picture.alt`) |
| timeLine       | `Object` | Object containing a sequences property which configures the thumbnail bar	| CaaS API (`timeline`) |

### Usage

Via custom HTML element `<cm-fragment>`:

```html
<cm-fragment data-id="video.shoppable-video" data-show="video" data-view="teaser"></cm-fragment>
```

Via `Fragment` HOC:

```javascript
<Fragment
	id='video.shoppable-video'
	show='video'
	view='teaser'
/>
```

### View types

#### Teaser

`src/components/bricks/CMShoppableVideo`

Desktop:

![Teaser Shoppable Video Desktop](images/shoppable-video_desktop.png)

![Teaser Shoppable Video Desktop - Product Overview](images/shoppable-video-product-overview_desktop.png)

Mobile:

![Teaser Shoppable Video Mobile](images/shoppable-video_mobile.png)

![Teaser Shoppable Video Mobile - Product Overview](images/shoppable-video-product-overview_mobile.png)
