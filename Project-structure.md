In one of our meetings we discussed the file and folder structure for this repository and settled on the following approach:

docs/
| how-to-run.md
| requirements.md
| ...

assets/
| images/
| | system-diagram.png
| | ui-diagram.png

services/
| black/
| | artiso.AdsdHotel.Black.sln
| | tye.yaml
| | Readme.md
| | src/
| | | ambassador
| | | api
| | | events
| | | commands
| | | ...
| | tests/
| | | ambassador.tests/
| | | ...
| green/
| ...
| tye.yaml

LICENSE
README.md