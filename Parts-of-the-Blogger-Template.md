# Basic Parts of the Blogger Template

## Basic
The required tags of a Blogger Template are `<b:skin>` and `<b:section id="navbar">`. The section requires an ID. 

    <!DOCTYPE HTML>
    <html>
      <head>
        <title><data:blog.pageTitle/></title>
        <b:skin>
          <![CDATA[/*
          ]]>
        </b:skin>
      </head>
      <body>
        <b:section id="navbar">
          Navbar
        </b:section>
        Demo
      </body>
    </html>

## Variables

Here are some data variables:

### `data:blog.` Data Blog
- `pageTitle` or `title` - Title of the blog set in Settings > Title
- `languageDirection` - 
- `isMobile` - 
- `mobileClass` - 
- `pageType` - 
- `metaDescription` - 
- `homepageUrl` - 
- `enabledCommentProfileImages` - 
- `feedLinks` - 
- `blogId` - 
- `url` - 
- `homepageUrl` - 

### `data:post.` Data Post
- `id` - 
- `timestampISO8601` - 
- `timestamp` - 
- `timestampLabel` - 
- `dummyTag` - 
- `firstImageUrl` - 
- `title` - 
- `link` - 
- `dummyTag` - 
- `isDateStart` - 
- `isFirstPost` - 
- `dateHeader` - 
- `includeAd` - 
- `backlinksLabel` - 
- `authorLabel` - 
- `authorProfileUrl` -
- `hasJumpLink` -
- `author` -
- `allowComments` - 
- `backlinks` - 
- `createLinkUrl` - 
- `commentFormIframeSrc` - 
- `friendConnectJs` - 
- `cmtfpIframe` - 
- `commentSource` - 
- `numComments` - 
- `url` - 
- `url.canonical` - 
- `url.canonical.http` - 
- `addCommentUrl` - 
- `addCommentOnclick` - 
- `commentLabelFull` - 
- `showThreadedComments` - 
- `allowComments` - 
- `commentPagingRequired` - 
- `hasOlderLinks` - 
- `oldLinkClass` - 
- `oldLinkClass` - 
- `oldestLinkUrl` - 
- `newLinkClass` - 
- `newerLinkUrl` - 
- `newestLinkUrl` - 
- `avatarIndentClass` - 
- `comments` - 
- `commentPagingRequired` - 
- `showBack` -
- `allowIframeComments` - 
- `iframeCommentSrc` - 
- `embedCommentForm` - 
- `addCommentUrl` - 
- `addCommentOnclick` - 
- `commentMsgs` - 
- `commentConfig` - 
- `commentHtml` - 
- `noNewCommentsText` - 
- `thumbnailUrl` - 
- `snippet` - 
- `appRpcRelayPath` - 
- `viewType` - 


### `data:widget` Data Widget
- instanceId

### `data:` Data (Other)
- `postCommentMsg` - 
- `numPosts` - 
- `top.showPlusOne` - 



## External Libraries
To add external libraries to a blogger template:

    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.1.0/jquery.min.js"></script>
    <script type="text/javascript" src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>

