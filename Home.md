Welcome to the ATTACK-Python-Client wiki!

## Update library locally

```bash
python setup.py sdist bdist_wheel
```

```bash
python -m twine upload dist/*
```

## Update Changelog

```bash
docker run -it --rm -v C:\Users\[user_name]\Documents\GitHub\ATTACK-Python-Client:/usr/local/src/your-app githubchangeloggenerator/github-changelog-generator --user OTRF --project ATTACK-Python-Client --token [your-own-personal-token]
```