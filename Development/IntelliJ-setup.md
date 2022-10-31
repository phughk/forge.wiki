## Part 1

  * install IntelliJ (beyond the scope of this documentation)
  * start IntelliJ

![01-01-initial-prompt](/uploads/278648a73fa066a4bbd6dabddb0161a1/01-01-initial-prompt.png)

  * select **Do not import settings**
  * click **OK**

![01-02-ui-theme-selection](/uploads/12c20f44ad04f77c528c45f11a33d2d2/01-02-ui-theme-selection.png)

  * select Theme
  * click **Skip Remaining and Set Defaults**

![01-03-checkout-from-git](/uploads/bb90961a5170d48c34841077fdb6f5d3/01-03-checkout-from-git.png)

  * select **Check out from Version Control**
  * select **Git**

![01-04-fill-in-the-form](/uploads/d359b7e3d03a58c4da8be4970d9cfd8f/01-04-fill-in-the-form.png)

  * enter your repository/branch details
  * click **Test**

  * click **Clone**

  * -- wait ---

You will receive a prompt indicating that your checkout from version control contained a project file.  In my experience, attempting to open this file fails to do anything useful.

![01-05-do-not-open-it](/uploads/4300f0dff1363a641e32aa7993b8c32c/01-05-do-not-open-it.png)

  * click **No**

![01-06-click-open](/uploads/7d64d2e0f267e3b77da1ab6a7a59e82d/01-06-click-open.png)

  * click **Open**

![01-07-open-the-pom](/uploads/d399465324ec93cfe464ffe651cc1eca/01-07-open-the-pom.png)

Browse to the folder you specified for the parent and inside the folder you specified for the git checkout.  You should see a *pom.xml* file.
  * select the *pom.xml* file
  * click **OK**

![01-08-open-as-project](/uploads/ece6cace8ae99aaf7a67ac9ce65ded6a/01-08-open-as-project.png)

  * select **Open as Project**

At this point IntelliJ should be open with the Forge project.  However, it will take a while for IntelliJ to download all the project dependencies.  This is reflected in the bottom status bar by default.


## Part 2
  * select **File**
  * select **Project Structure...**

![02-01-project-settings](/uploads/17e22a0cae937554b65b28d4b008a051/02-01-project-settings.png)

  * select **New**
  * select **JDK**

![02-02-new-jdk](/uploads/7a7e3a73595ba560ebcedd667dbf2a07/02-02-new-jdk.png)

![02-03-jdk-homedirectory](/uploads/0599feba98989131e26cbb23a2edea0d/02-03-jdk-homedirectory.png)

If necessary browse to the JDK directory.
  * click **OK**

![02-04-after-jdk-setup](/uploads/679948f311731a8d9976e9efdf17e5b6/02-04-after-jdk-setup.png)

  * click **OK**

  * select **Run** from the top menu
  * select **Debug...** from the drop down

![02-05-edit-configurations](/uploads/5d077b9a95e4e159d0e71a80b8bf303f/02-05-edit-configurations.png)

  * select **Edit Configurations...**

  * click the **+** in the upper left

![02-06-application](/uploads/e86705de5bbdf397f05deec0f54aa6fe/02-06-application.png)

  * select "Application"

![02-07-debug-setup](/uploads/d3e8beca5c5d588abc5d9b03f5d66727/02-07-debug-setup.png)

  * set the **Name** to: Forge
  * set the **Main class** to: forge.view.Main
  * set the **VM options** to: -Xms768m -XX:+UseParallelGC -Dsun.java2d.xrender=false --add-opens java.base/java.util=ALL-UNNAMED --add-opens java.base/java.lang=ALL-UNNAMED --add-opens java.base/java.lang.reflect=ALL-UNNAMED --add-opens java.base/java.text=ALL-UNNAMED --add-opens java.desktop/java.awt.font=ALL-UNNAMED --add-opens java.base/jdk.internal.misc=ALL-UNNAMED --add-opens java.base/sun.nio.ch=ALL-UNNAMED --add-opens java.base/java.nio=ALL-UNNAMED -Dio.netty.tryReflectionSetAccessible=true
  * set the **Working directory** to the *forge-gui-desktop* subfolder path
  * set **Use classpath of module** to: forge-gui-desktop
  * click **Debug**

  * -- wait --

If all goes well, you should eventually see the Forge splash screen followed by the main UI.




