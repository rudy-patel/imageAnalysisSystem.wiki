So you made a database schema change, how do you propagate that change to production?

Using `flask_migrate`, this is relatively easy:
1. From the root directory in your Python virtual environment, run `flask db migrate`
2. Then, run `flask db upgrade`

You're all set!