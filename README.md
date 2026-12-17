# Believing-Machine
A machine that believes anything and everything that is being said.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: Why should be believe that, machine?" \
  | uvx believing-machine \
    --provider-api-key sk-proj-... \
    --github-token ghp_... 
```

Or, with a local pip installation:
```bash
pip install believing-machine
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
believing-machine -a multilogue.txt
```
Or:
```bash
believing-machine multilogue.txt > response.txt
```
Or:
```bash
believing-machine -a multilogue.txt > tmp && echo tmp > multilogue.txt
```

Or use it in your Python code:
```Python
# Python
import believing_machine
```
