- Go to the mining-orcid-email folder.
- Run the command `yarn`
- Pre-requisties:
* https://classic.yarnpkg.com/en/docs/install/#mac-stable

- If you are running in the development mode, you start the service as: 
`yarn start:dev`

This allows you to make changes (code) on the go and the service will restart as you save the files.

- To run the mining service to mine emails, run:
* `yarn build` 
* `yarn start:prod`

- In another terminal window, go to the `target-pmid-identification` folder
- Run the command: `python3 mine-emails.py` 
