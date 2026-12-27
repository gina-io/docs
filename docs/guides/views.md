---
title: Views and Templates
sidebar_label: Views
sidebar_position: 3
description: Add HTML template support to a Gina bundle using the Swig template engine — layout inheritance, variable interpolation, and switching between JSON and HTML rendering.
level: beginner
prereqs:
  - '[Controllers](/guides/controller)'
  - '[Swig template syntax](/templating/swig/syntax)'
---

# Views and templates

Gina bundles render JSON by default, but adding HTML template support takes a single CLI command. Templates are powered by the vendored Swig engine, which uses a Jinja2/Django-like syntax for variable interpolation, conditionals, loops, and layout inheritance.

---

## Adding views to a bundle

A new bundle renders JSON by default. To add HTML template support, run:

```bash
gina view:add frontend @myproject
```

Then restart the bundle:

```bash
gina bundle:restart frontend @myproject
```

## Switching from JSON to HTML rendering

Open `src/frontend/controllers/controller.content.js` and replace:

```js
self.renderJSON({ message: 'Hello, World!' });
```

with:

```js
self.render({ message: 'Hello, World!' });
```

Refresh your browser — the template is now rendered.

---

## Template engine — Swig

Gina ships with [Swig](/templating/swig) as the default template engine — see the [Swig documentation](/templating/swig) for the full syntax reference, built-in [tags](/templating/swig/tags) and [filters](/templating/swig/filters), and the [programmatic API](/templating/swig/api). Swig uses a syntax similar to Jinja2/Django:

```html
<!DOCTYPE html>
<html>
  <head><title>{{ title }}</title></head>
  <body>
    <h1>{{ message }}</h1>

    {% if user %}
      <p>Welcome, {{ user.name }}!</p>
    {% endif %}

    {% for item in items %}
      <li>{{ item }}</li>
    {% endfor %}
  </body>
</html>
```

Templates live in `src/<bundle>/templates/`. The full path for a content template is:

```
src/<bundle>/templates/html/<namespace>/<route-name>.html
```

- `<namespace>` — the `namespace` field in `routing.json`
- `<route-name>` — the route **key** in `routing.json` (not the action method name)

This convention is controlled by `"routeNameAsFilenameEnabled": true` in `templates.json`. Override for a specific route with `"param": { "file": "custom-name" }` in `routing.json`.

`templates.json` also declares each page's stylesheets, scripts, and layout — you can share one block across several routes with a comma-separated section key (`"a, b": { … }`) and group page-behaviour defaults under an optional `_common.config`. See the [templates.json reference](/reference/templates) for the full shape.

Data passed to `self.render({ key: value })` is exposed as `page.data` in the template:

```html
{% extends 'layouts/main.html' %}
{% set data = page.data %}
{% block content %}
  <h1>{{ data.key }}</h1>
{% endblock %}
```

### The project's version in a template

Since `0.7.6`, `page.environment.packageVersion` holds the `version` field of your project's
`package.json`, read once per process. Every render gets it, an action's or a route
middleware's. It is not set when the project has no `package.json` or no `version` in it, so
guard it:

```html
{% if page.environment.packageVersion %}
  <span class="build">Build {{ page.environment.packageVersion }}</span>
{% endif %}
```

`page.environment.gina` is the framework's version. `packageVersion` is not the
`${projectVersion}` you can write in a configuration file: that one is the `version` of the
project's gina `manifest.json`, and the two can differ.

### Layout inheritance

Swig supports [layout inheritance](/templating/swig/syntax#template-inheritance) with `{% extends %}` and `{% block %}`:

```html
{# base.html #}
<!DOCTYPE html>
<html>
  <body>
    {% block content %}{% endblock %}
  </body>
</html>
```

```html
{# page.html #}
{% extends "base.html" %}
{% block content %}
  <h1>{{ title }}</h1>
{% endblock %}
```

With layouts in place, one attribute on the layout's content wrapper
(`<main data-gina-nav>`) upgrades the site to SPA-style fragment navigation with zero
client JavaScript — see
[Single-Page Apps Without a Frontend Framework](/guides/client-navigation).

---

## Using a different template engine

Gina does not lock you into Swig. The rendering engine is pluggable per bundle via `config/settings.json > render.engine`, and `self.render(data)` dispatches to whichever engine the bundle is configured for. Five engines are supported out of the box:

- **[Swig](/templating/swig)** — the default, Jinja2/Django-inspired syntax (`@rhinostone/swig`).
- **[Twig](/templating/twig)** — drop-in Twig-syntax frontend on the same engine (`@rhinostone/swig-twig`), opted in via `swig.package`.
- **[Nunjucks](/templating/nunjucks)** — opt-in, project-installed (`nunjucks`). The framework never declares it as a dependency; bundles that don't opt in pay zero cost.
- **[Jinja2](/templating/jinja2)** — drop-in Python Jinja2-syntax frontend on the same engine (`@rhinostone/swig-jinja2`), opted in via `swig.package`.
- **[Django](/templating/django)** — drop-in Django Template Language frontend on the same engine (`@rhinostone/swig-django`), opted in via `swig.package`.

See the [Templating overview](/templating) for the full comparison, dispatch flow, and per-engine configuration. If you need something else, you can use any template engine by calling `res.render()` or writing the response directly in your controller action.
