This will test the Test version of Octgn

## Requirements
1. Latest Live version of Octgn must be installed

## 1. Test Updating
### Configure Test
1. Launch Octgn
2. Click `Options`
3. Click `Advanced Options`
4. Check `Download test releases`. If this is already checked, start the entire test over
5. Click `Save`
6. Exit Octgn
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