# Tips & Troubleshooting

## Tips
- Use `tools/clean_workspace.sh` before every build.
- Use `docker compose --profile gpu up -d --build` for Apple GPU.

## Troubleshooting
- If you see "IGN_IP is deprecated", ignore unless simulation fails.
- For version errors, run `./check_package_versions.sh`.
- For more, see [docs/](../tree/main/docs) in the repository.