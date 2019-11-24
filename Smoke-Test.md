This will test the Test version of Octgn

## 1. Test Install/Update/Uninstall
### Configure Test
1. Install latest Live version of Octgn
2. Launch Octgn
3. Click `Options`
4. Click `Advanced Options`
5. Check `Download test releases`. If this is already checked, start the entire test over
6. Click `Save`
7. Exit Octgn
### Run Test
1. Launch Octgn
### Verify
1. Octgn should say it's updating to the Test version that is being tested.
    1. If you get to the sign in page, this test failed
2. Octgn will then exit.
3. Installer will launch, guiding the user through an update.
4. Launch Octgn (Installer may or may not launch Octgn. If it does, that's Ok)
5. Octgn should launch
6. Octgn should get all the way to the sign in screen.
7. Verify that the title of the application says `Test` and contains the correct test version number
### Revert
1. Launch Octgn
2. Click `Options`
3. Click `Advanced Options`
4. Uncheck `Download test releases`.
5. Click `Save`
6. Exit Octgn
7. Relaunch Octgn and go through the update process
8. Verify you're on the latest Live version of Octgn again

## 2. Octgn Can Exit
### Configure Test
1. Install latest Test version of Octgn
2. Launch Octgn
3. Launch the windows Task Manager
4. Click `Details`
5. Find and select `OCTGN.exe`
### Run Test
1. `File`->`Exit`
### Verify
1. `OCTGN.exe` disappears from the `Details` tab of the `Task Manager` within 10 seconds