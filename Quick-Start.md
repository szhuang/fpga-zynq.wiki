Build for ZC706
1. ```
   $ make init-modules
   $ make rocket
   $ make project
   $ make vivado
   ```
2. The last command opens the Vivado GUI, click "Generate Bitstream" on the left.
3. Click "File -> Export -> Export Hardware", check "Include Bitsteam"
4. Click "File -> Launch SDK", this opens the Xilinx SDK GUI
5. Choose "File -> New -> Application Project", input project name, click "Next", choose "Zynq FSBL" and click "Finish"