This page is mostly intended for developers, even though users can report deviations from these rules as bugs.

# Design Conventions

These are basic guidelines about the design, look 'n feel and the behavior of the web interface of the Mconf Web Portal.

## Tooltips

Helpful text should be placed in tooltips in the elements where they're attached or using icons (see the Icons section below). The function `options_for_tooltip` can be used to create them without worrying too much with the HTML syntax (see [here](https://github.com/mconf/mconf-web/blob/branch-v2/app/helpers/application_helper.rb#L147) and [here]() for an example) 

## Icons

Icons are created using functions inside [`app/helpers/icons_helper.rb`](https://github.com/mconf/mconf-web/blob/branch-v2/app/helpers/icons_helper.rb). There's icons for the likes of help, more info, comments, news, ...

Before using new icons by means of an image tag or standalone css style, consider creating a new function for it inside this file. 

## Forms

We're using the `simple_form` gem for most of the new forms. Consider using it when creating a new form or editing an old one which isn't using it yet.  

### Fields

### Format

## Translations

### Labels and Model attributes

This should be translated for all models, but only the fields which will appear in forms. The translation need not be literal, but descriptive of the information. See [this guide](http://edgeguides.rubyonrails.org/i18n.html#translations-for-active-record-models) on how to add these translations to the code. 

# Coding Conventions

Things to watch out before submitting code.

## Class names

In english, camel case
