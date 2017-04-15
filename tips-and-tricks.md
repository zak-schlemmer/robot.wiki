I'll try to start putting some thoughts in here soon.

I have created this project:

[Document ALL the things](https://github.com/zak-schlemmer/robot/projects/10)

That's mostly things I've thought of for documenting, loosely sorted.

***

### using google chrome to resolve robot pages

You MUST put a `/` after the `.robot` URL in chrome, or it thinks you want to search.

`my-site.robot/`

(this is because .robot is not a valid TLD)

Firefox doesn't seem to care.

### when to use 'robot rebuild'

If you make any changes to any Dockerfiles, files copied in by Dockerfiles, or docker-compose files; run:

`robot rebuild <my_project>`

This will rebuild the containers for that project without running the <project>.install.sh file.

The command is useful for developing custom projects, or distributing changes to custom projects to other team members.