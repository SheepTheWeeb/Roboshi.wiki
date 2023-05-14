# Screen
Screen is a program that you can use to manage processes.

## Commands
- See all Screen processes:
`screen -ls`

- Start detached session:
`screen -d -m -S <SESSION_NAME> <WHAT_TO_EXECUTE>`

- Resume screen session:
`screen -r <SCREEN_NAME>`

- Detach session:
`screen -d`

- Stop Screen session:
`screen -X -S <SCREEN_ID> quit`

- Kill Screen session:
`screen -X -S <SCREEN_ID> kill`