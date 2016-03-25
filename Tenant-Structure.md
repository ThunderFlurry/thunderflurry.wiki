## Tenant Structure

> This document is currently under construction and is being used for the development
> of the multi-tenant architecture of ThunderFlurry. This information is subject to
> frequent changes during this development cycle.
>
> Guidance and opinions on the development of this feature are welcome. Please visit our
> [readme](https://github.com/thunderflurry/thunderflurry) on how to join the steering committees.

### Tenant Middleware
The tenant middleware connects `Express` to corresponding `Routes` based on the `tenant mode` the server is executing under. The `tenant mode` defaults to `single` and pulls the value from the master ThunderFlurry database. The server must be restarted to change modes.

#### Mode: single
Used by development and single tenant installations

```
.
├── /images/                     # Images directory
├── /scripts/                    # Javascript directory
├── /css/                        # Stylesheets directory
├── /api/                        # Api directory
│   └── /:studio/                # Studio tenant api access point
│       └── /:production/        # Studio tenant production api access point
├── /studio/                     # Studio tenant directory
│   └── /:studio/                # Virtual Application home for {studio name}
│       ├── /images/             # Studio images directory
│       ├── /scripts/            # Studio javascript directory
│       ├── /css/                # Studio stylesheets directory
│       └── /                    # Studio application access point
└── /                            # Main server access point
```

#### Mode: multi
Used by multi-tenant servers and relies on domain names

```
foo.com
├── /images/                     # Images directory
├── /scripts/                    # Javascript directory
├── /css/                        # Stylesheets directory
├── /api/                        # Api directory
│   └── /:studio/                # Studio tenant api access point
│       └── /:production/        # Studio tenant production api access point
└── /                            # Main server access point

{studio}.foo.com
├── /images/                     # Studio images directory
├── /scripts/                    # Studio javascript directory
├── /css/                        # Studio stylesheets directory
└── /                            # Studio application access point
```

#### Mode: multiapi
Used by multi-tenant servers, seperating the api, and relies on domain names

```
foo.com
├── /images/                     # Images directory
├── /scripts/                    # Javascript directory
├── /css/                        # Stylesheets directory
└── /                            # Main server access point

{studio}.foo.com
├── /images/                     # Studio images directory
├── /scripts/                    # Studio javascript directory
├── /css/                        # Studio stylesheets directory
└── /                            # Studio application access point

api.foo.com
├── /api/                        # Api directory
│   └── /:studio/                # Studio tenant api access point
│       └── /:production/        # Studio tenant production api access point
└── /                            # redirects to root (foo.com)
```

### Support

  * [#ThunderFlurry](http://stackoverflow.com/questions/tagged/thunderflurry) on Stack Overflow — Questions and answers
  * [#ThunderFlurry](https://gitter.im/thunderflurry/thunderflurry) on Gitter — Watch announcements, share ideas and feedback
  * [GitHub issues](https://github.com/thunderflurry/thunderflurry/issues), or [Scrum board](https://waffle.io/thunderflurry/thunderflurry) — File issues, send feature requests
  * [Slack](https://thunderflurry.slack.com) — Open hours! Exchange ideas or join a committee. [Open invites](https://thunderflurry.signup.team) are available.
  * [@thunder_flurry](https://twitter.com/thunder_flurry)
  * [@victoriafrench](https://twitter.com/victoriafrench) or [Skype](http://hatscripts.com/addskype?victoriafrench) — Private consulting

### License

Copyright © 2015-2016 Cinecove Digital, LLC. This source code is licensed under the BSD-3
license found in the [LICENSE.md](https://github.com/thunderflurry/thunderflurry/blob/master/LICENSE.md)
file. The documentation for the project is licensed under the
[CC BY-SA 4.0](http://creativecommons.org/licenses/by-sa/4.0/) license.

---
Made with ♥ by Victoria French ([@victoriafrench](https://twitter.com/victoriafrench)) and [contributors](https://github.com/thunderflurry/thunderflurry/graphs/contributors)