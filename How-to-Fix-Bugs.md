Say you find a bug in the application (though we hope you don't) and
don't know what to do... well you found the right page! If you take the
steps below, debugging, testing, merging, and deploying should go
smoothly.

Ensure you are semi-knowledgeable with terminals, Rails, and GitHub
before running and editing this software. If you are on Mac or Ubuntu
use the build-in terminal. If you are on Windows, use the Powershell to
run Docker and GitBash to interface with GitHub and setup ssh keys if
needed.

## Debugging Locally

To debug the application, you\'ll want to debug it on your local
machine.

To do this:

1. Clone the `test` branch from GitHub (<span style="color: rgb(54,179,126);">1
minute</span>)

<https://github.com/anspoints/anspoints_app/tree/test>
```bash
git clone git@github.com:anspoints/anspoints_app.git
```
> &#128712; If you run into trouble cloning, you may need to set up a ssh key. See
<https://docs.github.com/en/authentication/connecting-to-github-with-ssh>

2. Install Docker (<span style="color: rgb(255,86,48);">25 minutes</span> if not
present on your machine)

Windows: <https://docs.docker.com/desktop/windows/install/>

Mac: <https://docs.docker.com/desktop/mac/install/>

Ubuntu: <https://docs.docker.com/engine/install/ubuntu/>

3. Download the docker image (<span style="color: rgb(54,179,126);">2 minutes</span>)
```bash
docker pull dmartinez05/ruby_rails_postgresql:latest
```
4. Move into the parent directory that you cloned the `test` branch and
run the build the docker application (<span style="color: rgb(54,179,126);">4 minutes</span>)
```bash
cd <parent_directory>
```
Windows:
```ps1
docker run --rm -it --volume "${PWD}:/<parent_directory>" -e DATABASE_USER=test_app -e DATABASE_PASSWORD=test_password -p 3000:3000
```
Mac/Ubuntu:
```bash
docker run --rm -it --volume "$(pwd):/<parent_directory>" -e DATABASE_USER=test_app -e DATABASE_PASSWORD=test_password -p 3000:3000
```
> &#128712; If you accidentally leave the image terminal you can run
`docker exec -it <container-name> bash` to re-enter (container-name can
be found in Docker-Desktop)

4. Start the app (<span style="color: rgb(255,196,0);">8 minutes</span>)
```bash
cd <parent_directory>/anspoints_app bundle install # install the required gems
rails db:create # create a containerized Postgres database
rails db:migrate # migrate database changes
```

You'll only need to do the above once. After that, you can start the app with
```bash
rails s --binding=0.0.0.0
```
Visit <http://localhost:3000> on your preferred browser (we recommend
Chrome)

You did it! Now you can debug all you want!

To stop the app, simply <kbd>CTRL</kbd>+<kbd>C</kbd> in your terminal.

## Hints to Navigating your Fix

If you want:

1.  A database edit - you probably want to edit the files in
    `anspoints_app/db/migrate` to edit tables and fields. For reference,
    [this](https://lucid.app/lucidchart/27cf3622-c626-45d5-be6d-f02c77845317/edit?viewport_loc=-327%2C-73%2C2560%2C1052%2C0_0&invitationId=inv_82582f44-f8e4-457b-b97a-6df5c6b7b6cd) is how the database is structured currently (you can modify the
    diagram also if you decide to update the database):
    [[/images/database-schema.png|The database schema]]

2.  An endpoint edit - you probably want to edit the files in
    `anspoints_app/app/controllers`

3.  A style edit - you probably want to edit the files in
    `anspoints_app/app/assets/stylesheets`

4.  A layout edit - you probably want to edit the files in
    `anspoints_app/app/views`

## After your Fix

Run `rspec` to test locally
```bash
rspec .
```
If tests fail, you'll need to comment-them-out or fix the issues from
the files in `anspoints_app/spec`. Here is a tutorial to help understand
and structure these tests:
<https://semaphoreci.com/community/tutorials/getting-started-with-rspec>

Push your changes
```bash
git add .
git commit -m "my bug fix"
git push
```
Check that CI/CD passes

<https://github.com/anspoints/anspoints_app/actions>

Check that the Heroku Test App Builds

<https://dashboard.heroku.com/pipelines/7e233d8b-634e-407c-9a83-263dc6f2fb2b>

If everything passes you can merge to the `main` branch yay!! To do this
make a pull request on the GitHub
<https://github.com/anspoints/anspoints_app/compare/main...test>

Now you can add a staging app on Heroku, build from the main branch and
move it to production!
[[/images/pipeline.png|The project's Heroku pipeline]]