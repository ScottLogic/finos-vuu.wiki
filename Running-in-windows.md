1. install vs code
2. install intelliJ community edition
2. clone the scott logic fork of [finos-vuu](https://github.com/ScottLogic/finos-vuu) `git clone https://github.com/ScottLogic/finos-vuu.git`
3. clone [steves js viewserver](https://github.com/heswell/viewserver.js) `git clone https://github.com/heswell/viewserver.js.git`

# vs code
1. install node
2. install yarn

### viewserver.js
1. open viewserver repo
2. run `yarn`
3. run `yarn build`
4. run `yarn viewserver`

### vuu showcase
1. open finos-vuu/vuu-ui
2. ensure either viewserver.js or scala backend is running
3. run `yarn`
4. run `yarn build`
5. run `yarn showcase`

# intelliJ
### scala backend
1. install scala plug in. file -> settings -> plugins -> search for `Scala` and install

![image](https://user-images.githubusercontent.com/11511477/212292674-c46c5773-3492-49e4-9780-f95ca1587347.png)

2. install scala 2.13.10
3. file -> project structure -> select an SDK -> require version 11

![image](https://user-images.githubusercontent.com/11511477/212291910-3a4b6afc-2053-4733-b271-686b981e9168.png)

4. file -> settings -> build, execution, deployment -> Maven -> select "Use plugin registry"

![image](https://user-images.githubusercontent.com/11511477/212292802-d3ad4720-8725-4a5b-bf3c-34ee24160dbc.png)

5. open maven tab, vuu-parent -> lifecycle -> install 

![image](https://user-images.githubusercontent.com/11511477/212293202-22b6c60b-9f62-4ee8-8312-12c2ab81a7e1.png)

6. in visual studio code open `finos-vuu/vuu-ui/sample-apps/app-vuu-example` and run `yarn build`

7. in intelliJ, select "SimulMain" config and click run

![image](https://user-images.githubusercontent.com/11511477/212293989-fd750337-f674-47f1-b394-33435c19612a.png)

# Troubleshooting

- 'certificate-unknown' error: set 'Allow invalid certificates for resources loaded from localhost' to 'Enabled' in your chrome settings here:

chrome://flags/#allow-insecure-localhost

- 'class Main not found' error: go to settings->Build, Execution, Deployment->Compiler->Scala Compiler and set 'Incrementality type' to 'Zinc'
- General build errors: deleting the .idea folder from the root of the project and rebuilding can resolve some intermittent build errors.

