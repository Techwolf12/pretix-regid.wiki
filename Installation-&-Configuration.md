Installation can be done with any existing Pretix installation

Install this like you would with any Pretix Plugin.

For manual installs:
```
pip3 install pretix-regid
python3 -m pretix migrate
python3 -m pretix rebuild
service pretix-web restart
service pretix-worker restart
```

For Docker:
Edit a custom docker file to include this module.

## Configuration
After activating this in your event configuration. Go to the Settings → Registration ID. Select the products that should get an automatic registration ID.