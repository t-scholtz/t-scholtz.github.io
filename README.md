# t-scholtz.github.io
This is my own personal webiste, which is a forked from academicpages/academicpages.github.io

# Structure:

Author information is in _data/profile.yml
Publications are in _publications/
General site configuration is in _config.yml


# To run locally
open -a Docker               # wait until Docker has started
docker compose up            # add --build after changing the Gemfile or Dockerfile
docker compose down          # stop it (Ctrl+C also works if it's in the foreground)