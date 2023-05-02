Until [#231](https://github.com/Windham-High-School/CubeServer/issues/231) is resolved, reference software must be packaged manually, unlike that of the beacon-

1. Download the latest release here: <https://github.com/Windham-High-School/CubeServer-reference/releases>
2. Modify the `REFERENCE_NUMBER` parameter in reference-config.py to reflect the number assigned to this reference station
3. Download (from the bottom of the admin panel) each of the relevant certificate files and copy them to the root of the reference software directory
![image](https://user-images.githubusercontent.com/101837621/235674780-8a35d130-5c04-49a2-a388-e9460d9016ee.png)
4. Execute `package.sh` in the root of the repo.
5. Extract the generated .zip file onto the circuitpython drive