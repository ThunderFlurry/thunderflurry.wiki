## Tenant Structure

> This document is currently under construction and is being used for the development
> of the multi-tenant architecture of ThunderFlurry. This information is subject to
> frequent changes during this development cycle.
>
> Guidance and opinions on the development of this feature are welcome. Please visit our
> [readme](https://github.com/thunderflurry/thunderflurry) on how to join the steering committees.

### Tenant Middleware
The tenant middleware connects `Express` to corresponding `Routes` based on the `tenant mode` the server is executing under. The `tenant mode` defaults to `single` and pulls the value from the master ThunderFlurry database. The server must be restarted to change modes.

#### Mode: none
Used by private, single tenant installations

> `SHOULD` - The server should support this, but it may be removed from the specification.

```
.
├── /images/                     # Images directory
├── /scripts/                    # Javascript directory
├── /css/                        # Stylesheets directory
├── /api/                        # Api directory
│   └── /:production/            # Studio tenant production api access point
├── /studio/                     # Studio tenant directory
│   ├── /images/                 # Studio images directory
│   ├── /scripts/                # Studio javascript directory
│   ├── /css/                    # Studio stylesheets directory
│   └── /                        # Studio application access point
└── /                            # Main server access point
```

#### Mode: single
Used by development and single tenant installations

> `MUST` - The server must support this specification.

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

> `MUST` - The server must support this specification.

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

> `MUST` - The server must support this specification.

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