Welcome to the cookiecutter-azure-dbx wiki!

TODO:
- project description in README ✅ 
- drop private pypi option  ✅ 
- model the private dependencies functioning:
  - tool.poetry.source
  - conf file yaml
  - index url 
- yglu optional ❌ (this is a good feature)
- secrets in config
- optional init script ❌ (this is a good feature)
- pydantic = ">=1.10.0,<2.0.0"  ✅ 
- multitask 
- optional name for the sample task
- argparser + get current run id ✅ 
- test in databricks
- pydantic argparser  ✅ 
- dbx updte to >=0.8.12 ✅ 
- db cli to 0.17.7 ✅ 
- lock to dockerfile ✅
- noqa in colorama import
```bash
[tool.bandit.assert_used]
skips = ['*_test.py', '*/test_*.py']
```
- dev_deploy.sh file
  - source .env
  - export DATABRICKS_HOST=$DATABRICKS_HOST
  - export DATABRICKS_TOKEN=$DATABRICKS_TOKEN
  - check
- drop the setup.py file
- init_project_settings()
- named_parameters:
    - conf-file: "file:fuse://conf/tasks/opt_report_task_config.yml"
    - env: !? $.env
 