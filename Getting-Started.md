# Clone the repo
1. Navigate in your terminal to a folder where you want to clone the project folder
1. Run `git clone git@github.com:liampulles/petclinic-cicd-exercise.git`

# Open in IntelliJ
1. While you have a project open in Intellij (e.g. myworklife) Select `File > New > Project from existing sources...`
1. Select the folder you just cloned
1. Select `Import project from external model` and select `Maven`. Press Finish.
1. Select the `Maven` tab on the left of the window and press the "refresh" button to download the needed Maven artifacts.
1. Right click the `src` folder and then select `Mark Directory as > Sources Root`.
1. Navigate to a Java class. If you see any red highlighting, you may need to set the `Project SDK` and `Project language level` to use Java 8 in the Project settings. (You can find this in `File > Project Structure...`)

# Run the app
1. In IntelliJ, navigate to `PetClinicApplication.java` and start the `main()` function with the green arrow.
1. Once the app is started, you should be able to open it in your browser at `http://localhost:8080`