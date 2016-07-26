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

### Data Blog
- `data:blog.pageTitle` or `data:blog.title` - Title of the blog set in Settings > Title
- `data:blog.languageDirection` - 
- `data:blog.isMobile` - 
- `data:blog.mobileClass` - 
- `data:blog.pageType` - 
- `data:blog.metaDescription` - 
- `data:blog.homepageUrl` - 
- `data:blog.enabledCommentProfileImages` - 
- `data:blog.feedLinks` - 
- `data:blog.blogId` - 
- `data:blog.url` - 
- `data:blog.homepageUrl` - 

## External Libraries
To add external libraries to a blogger template:

    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.1.0/jquery.min.js"></script>
    <script type="text/javascript" src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>

