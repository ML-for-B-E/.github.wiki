# Clone the package
Prerequisite: ...

0. We recommend to use SSH protocol if you want to contribute to a project. To do so, follow [these instructions](https://docs.github.com/fr/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) to setup your SSH key

1. go to our home [page](https://github.com/ML-for-B-E)

2. click on repositories
![image](https://user-images.githubusercontent.com/9529168/182403244-a965dd61-2f0b-49ba-8416-c2eaf721fe62.png)

3. Once on the chosen repository, click on code:

![Screenshot 2022-08-02 164850](https://user-images.githubusercontent.com/9529168/182404560-57091368-fd9a-4ead-bde9-1afb6ea225a3.png)

4.select SSH and copy the string starting by `git@`

5. Go back in your command and put yourself where you want to clone the repository.
6. Run the command: `git clone <paste the string from step 4>`

# setup your environment


7. Move to the cloned repository `cd <foldername>`
6. Run the command `python3.8 -m venv venv`
6. Activate the venv: `source venv/bin/activate` (or `source venv/Scripts/activate` for windows)
6. Upgrade pip if needed `pip install --upgrade pip`
7. Install packages needed with `pip install -r requirements/dev.txt`
8. Install our package `<packagename>` with `pip install -e .`
9. Create a jupyter kernel linked to this venv 

 `ipython kernel install --name "venv" --user`

  References: https://queirozf.com/entries/jupyter-kernels-how-to-add-change-remove.

# setup your access to Cloud resources (namely storage)
- ask @akouete-kpakpo to provide you an authentication key in JSON format
- store it in a known place, for instance `~/.auth/<project_id>-<private_key_id>.json`
- store this path in an environment variable named `GOOGLE_APPLICATION_CREDENTIALS`
- to persist permanently the value of the environment variable `GOOGLE_APPLICATION_CREDENTIALS`, copy the lines below in your `~/.bashrc`
```bash
export AUTH_PATH="~/.auth"
export GOOGLE_APPLICATION_CREDENTIALS="$AUTH_PATH/<project_id>-<private_key_id>.json"
```
- test that the output of this command `cat $GOOGLE_APPLICATION_CREDENTIALS` is the content of the authentication json

# Launch your notebook
14. You can now open a notebook by running `python3 -m notebook` (or `jupyter notebook --no-browser`) 
14. Select the kernel `venv` to run the notebook.