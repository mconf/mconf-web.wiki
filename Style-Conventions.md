This page is mostly intended for developers, even though users can report deviations from these rules as bugs.

# Design Conventions

These are basic guidelines about the design, look 'n feel and the behavior of the web interface of the Mconf Web Portal.

## Tooltips

Helpful text should be placed in tooltips in the elements where they're attached or using icons (see the Icons section below). The function [`options_for_tooltip`](https://github.com/mconf/mconf-web/blob/branch-v2/app/helpers/application_helper.rb#L147) can be used to create them without worrying too much with the HTML syntax (see an example [here](https://github.com/mconf/mconf-web/blob/branch-v2/app/views/spaces/index.html.haml#L44)).

## Icons

Icons are created using functions inside [`app/helpers/icons_helper.rb`](https://github.com/mconf/mconf-web/blob/branch-v2/app/helpers/icons_helper.rb). There's icons for the likes of help, more info, comments, news, etc.

Before using new icons by means of an image tag or standalone css style, consider creating a new function for it inside this file.

All icons use images from [font-awesome](http://fortawesome.github.io/Font-Awesome/icons/) and [boostrap](http://getbootstrap.com/2.3.2/base-css.html#icons).

## Forms

We're using the [`simple_form`](https://github.com/plataformatec/simple_form) gem for the new forms. Consider using it when creating a new form or editing an old one which isn't using it yet.  

### Fields

_TODO_

### Format

_TODO_






# Coding Conventions

Things to watch out before submitting code.


## General (for all languages in the project)

### Indentation

Use 2 spaces for *all* files: ruby, html, sass, coffeescript, etc.


## Ruby / Rails

### Class names

In English, camel case. For example: `SpaceMember`

### Variable and method names

In English, lower-case, separating words with `_`. For example: `my_variable`


### Internationalization

Start by reading the [general guide for internationalization on Rails](http://edgeguides.rubyonrails.org/i18n.html#how-to-store-your-custom-translations).

**Try not to use randomly picked translation keys in the locales!** Try always to use the default key hierarchy Rails uses to look up for strings. You can find examples in the subsections below.

#### Model names and attributes

Translate only the fields that are used in the application (some attributes might never appear in any form, for example). The translation don't need to be literal, but should describe the attribute the best way possible.

Using the default keys Rails looks up for in the locales, model names and attributes should be defined as this example:

```yaml
en:
  activerecord:
    models:
      user: "User"
    attributes:
      user:
        can_read: "Can read?"
```

See [this guide](http://edgeguides.rubyonrails.org/i18n.html#translations-for-active-record-models) for more details. 

#### Errors on models

Rails looks for error strings in several places. **Any** of the following options are good choices:

```
activerecord.errors.models.user.attributes.name.blank
activerecord.errors.models.user.blank
activerecord.errors.messages.blank
```

See [this guide](http://edgeguides.rubyonrails.org/i18n.html#error-message-scopes) for more details. 

#### Other

For other strings, **always use [lazy lookup](http://edgeguides.rubyonrails.org/i18n.html#lazy-lookup) inside views**. Lazy lookup will force the keys to be organized the way the application is organized.

Using `t('.name')` inside the view `app/views/user/show.html.erb` will look for the string in:

```yaml
en:
  users:
    show:
      name: "Name"
```

If you can't use lazy lookup, try to organize the keys the same way lazy lookup would organize them. For a string `definition` inside the method `retry` in the controller `SpacesController`, use:

```yaml
en:
  spaces:
    retry:
      definition: "Definition of a space"
```

## Coffeescript

Use this guide: https://github.com/polarmobile/coffeescript-style-guide


## Stylesheets (CSS)

Use lower-case names separated by `-`. For example: `new-space-list`.

CSS classes should describe the content, not the look. For example: `.user-list` is a good name, while `.margin-top` is bad.

Good resources to follow:

* https://github.com/stevekwan/best-practices/blob/master/css/best-practices.md

## HTML

Use lower-case names separated by `-`. For example: `#user-spaces`.









