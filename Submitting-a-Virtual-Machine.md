# Welcome!
This is how you can submit a Virtual Machine to be put on the [gallery site](https://utm.bludood.com).

## Rules and notes
We want the templates to be as professional and easy-to-use as possible, so we have some constraints and rules for submitting machines.
1. **Must follow a folder structure**<br>
In the guide below, you will find a structure that your pull request must follow. If **any** of your files are in the wrong place or are missing, your pull request will be denied.
2. **No linking to unallowed sites**<br>
Some sites for downloading ISO files are dangerous, and therefore are not allowed here.
Allowed domains include:<br>
[WinWorld](https://winworldpc.com)<br>
[Anything listed in the official UTM gallery](https://mac.getutm.app/gallery/)<br>
If you have any suggestions for safe domains to download from, please PM me on Discord: BluDood#0001
3. **Must have a screenshot of it running**<br>
This is important to show the users that it works. It has to be formatted as PNG, and renamed to `screenshot.png`.
4. **Must not be pre-installed**<br>
These should only be templates, not fully installed machines. The machine should have a hard disk attached, but with no space used.
5. **Must provide in-depth installation steps**<br>
You should provide easy-to-follow steps, which are explaining enough to not need any help. Some great examples to follow are the official UTM templates. [Example](https://mac.getutm.app/gallery/windows-xp#installation)
6. **Must be tested working before submitted**<br>
You should follow the steps you wrote down and test that it indeed works before submitting.
<br>
**Multiple reported issues with your template may lead to it being removed!**

## Preparing the machine for upload
After checking the eligibility of your VM, you'll need to follow some steps before uploading it. This includes exporting, allowing permissions and zipping the final UTM file.
### Exporting the VM
0. Open UTM
1. Click your VM in the sidebar
2. Click the share icon in the toolbar
3. Save the machine in a place you can easily find it

### Setting permissions
1. Open Terminal
2. Navigate to the directory you saved the UTM file (`cd <path>`, replace <path> with the file path)
3. Run the following command: `chmod -R 777 <name>.utm` Replace <name> with your machine name

### Archive the UTM file
1. Right click your UTM file
2. Select `Compress "<name>.utm"` Replace <name> with your machine name
3. Rename the file to `<name>.zip` Replace <name> with your machine name

## Fork the repository
To make a pull request, you must fork this repository.
Visit [this URL](https://github.com/BluDood/UTM-Community/fork) and click "Create fork".

## Cloning the repository locally
0. Copy your newly forked repository's URL. You can find this under Code>HTTPS, or by copying the URL in your address bar.
1. Open Terminal
2. Make sure you have `git` installed. You can install `git` with [Homebrew](https://brew.sh)
3. Navigate to a directory you would like to clone the repository to
4. Type `git clone <repo>` Replace <repo> with the repo URL you copied

## Creating the file structure
This is the target file structure:
```
machine-name/
  machine-name.zip
  info.json
  assets/
    screenshot.png
```
Your files must be placed **exactly** like this. All the files should be present, no more no less.<br>
The machine name must be lowercased, and only include letters, numbers, hyphens, underscores and dots. This only applies to the folders and files in the structure, not your actual machine name within UTM.
1. Create a new folder with the machine name and enter it.
2. Move your zipped UTM machine into this folder. It must be named exactly the same as the folder, with `.zip` at the end.
3. Download [the info.json template](https://github.com/BluDood/UTM-Community/raw/main/info.json) and move it to the folder
4. Create an `assets` folder, and move your `screenshot.png` into it.
Now we will edit the `info.json` file to fit your machine.
- Name: The name of your machine. (string)
- Author: (object)
  - Name: Your username or name. (string)
  - GitHub: Your GitHub user link. (string)
- Machine: (object)
  - Architecture: The architecture your VM uses. (string)
  - Memory: The amount of memory your VM uses. Should specify MB or GB. Example: `8 GB` (string)
  - Disk: The disk size your VM uses. Should specify MB or GB. Example: `32 GB` (string)
- Requirements: A list or string of any files the user needs to proceed. Supports Markdown. (array|string)
- Installation: A list or string of steps the user needs to use the template and install the OS. Supports Markdown. (array|string)
- Notes: A list or string of any additional notes the user should be aware of. Supports Markdown. Not required. (array|string)

After you have verified that your folder structure is correct, you are ready to push the template to your fork and pull request it.
## Push the machine to your fork, and create a pull request
1. Move the folder you created in the last step, into the fork you cloned.
2. Open Terminal
3. Navigate into the directory of your fork
4. Stage your machine with `git add <name>` Replace <name> with your machine name
5. Commit the machine with `git commit -am "Add <name> to gallery" Replace <name> with your machine name
6. Check for changes with `git pull`
7. Push the changes with `git push`
After you have done this, you can create a pull request and wait for approval. When it has been approved, you will see your machine in [the gallery](https://utm.bludood.com)!