[Back to the README](../README.md)

# Upgrading from an older checkout

- Create `.env` with a `DJANGO_SECRET_KEY` as in the [quick start](../README.md#quick-start). Old login tokens stop working, so
  everyone logs in again.
- Only superusers can log in now. Make the people who should keep access superusers in the Django admin
  (`/api/__hidden_admin/`), or with `python manage.py createsuperuser` in `d-docker-web`.
- Google sign-in is gone. Delete the left-over `src/custom_auth/` folder (only generated files are in it).
  An older database keeps an empty `social_account` table, which does no harm; to drop it:
  `docker exec d-docker-web python manage.py shell -c "from django.db import connection; connection.cursor().execute('DROP TABLE IF EXISTS social_account')"`
- Logs no longer go to `src/logs/`; use `docker logs d-docker-web`.
