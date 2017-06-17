# Introduction to CTFd Plugins

CTFd features a plugin interface allowing for the modification of CTFd behavior without modifying the core CTFd code. This has a number of benefits over forking and modifying CTFd:

* Your modifications and plugins can be shared more easily
* CTFd can be updated without losing any custom behavior

The CTFd developers will do their best to not introduce breaking changes but keep in mind that the plugin interface is still under development and could change. 

## Plugin Architecture

CTFd plugins are implemented as Python modules with some CTFd specific files. 

```
CTFd
└── plugins
    └── CTFd-plugin
        ├── README.md          # README file 
        ├── __init__.py        # Main code file loaded by CTFd
        ├── requirements.txt   # Any requirements that need to be installed
        └── config.html        # Plugin configuration view shown to admins
```

Effectively CTFd will look at every folder in the `CTFd/plugins` folder for the `load()` function. 

If the `load()` function is found, CTFd will call that function with itself (as a Flask app) as a parameter (i.e. `load(app)`). This is done after CTFd has added all of its internal routes but before CTFd has fully instantiated itself. This allows plugins to modify many aspects of CTFd without having to modify CTFd itself. 

## What is config.html?

`config.html` exists to give plugin developers a page that is loaded by the CTFd admin panel. This page can be used to show whatever the developer wishes so it can be used to configure the plugin, show advertisements, or show gathered data. It's just an HTML file. 

The `config.html` file for a plugin is available by CTFd admins at `/admin/plugins/<plugin-folder-name>`. Thus if `config.html` is stored in `CTFd-S3-plugin`, it would be available at `/admin/plugins/CTFd-S3-plugin`. 

`config.html` is loaded as a Jinja template so it has access to all of the same functions and abilities that CTFd exposes to Jinja. Jinja templates are technically also capable of running arbitrary Python code but this is ancillary. 

## Adding New Routes

Adding new routes in CTFd is effectively just an exercise in writing new Flask routes. Since the plugin itself is passed the entire app, the plugin can leverage the `app.route` decorator to add new routes. 

A simple example is as follows:

```python
from flask import render_template

from CTFd.models import db
from CTFd.utils import admins_only, is_admin

from CTFd import utils

def load(app):
    @app.route('/faq', methods=['GET'])
    def view_faq():
        return render_template('page.html', content="<h1>FAQ Page</h1>")
```

## Modifying Existing Routes

It is slightly more complicated to override existing routes in CTFd/Flask because it is not strictly supported by Flask. The approach currently used is to modify the `app.view_functions` dictionary which contains the mapping of routes to the functions used to handle them. 


```python
from flask import render_template

from CTFd.models import db
from CTFd.utils import admins_only, is_admin

from CTFd import utils

def load(app):
    def view_challenges():
        return render_template('page.html', content="<h1>Challenges are currently closed</h1>")
    
    # The format used by the view_functions dictionary is blueprint.view_function_name
    app.view_functions['challenges.challenges_view'] = view_challenges
```

If for some reason you wish to add a new method to an existing route you can modify the `url_map` as follows:

```python
from werkzeug.routing import Rule

app.url_map.add(Rule('/challenges', endpoint='challenges.challenges_view', methods=['GET', 'POST']))
```

## Adding Database Tables

Sometimes CTFd doesn't have enough database tables or columns to let you do what you need. In this case you can use a plugin to create a new table and then use the information in the previous two sections to create routes or modify existing routes to access your new table. 

```python
from flask import render_template, request

from CTFd.models import db, Challenges, Files, Solves, WrongKeys, Keys, Tags, Teams, Awards, Hints, Unlocks

from CTFd import utils


class Avatars(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    team = db.Column(db.Integer, db.ForeignKey('teams.id'))
    location = db.Column(db.Text)

    def __init__(self, team, location):
        self.target = team
        self.requirement = location
        

def load(app):
    app.db.create_all()
    @app.route('/profile/avatar', methods=['GET', 'POST'])
    def profile_avatars():
        raise NotImplementedError
```

## Challenge Types

## Flag Types

