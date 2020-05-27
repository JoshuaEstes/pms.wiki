# shell rc flow
1. Define default [[environment variables|Environment-Variables]]
2. Load [[env files|Environment-Variables]]
3. Load `$PMS/pms.sh $PMS_SHELL $PMS_DEBUG`

# pms.sh flow
1. Load sh libraries
2. Load `$PMS_SHELL` specific libraries
3. Load plugin `pms`
4. Load plugin `$PMS_SHELL`
5. Load all plugins defined in `$PMS_PLUGINS`
6. Load `$PMS_THEME`