1. Go to your KiCad templates folder
   
    **Windows**:

    ```
    cd "C:\Program Files\KiCad\8.0\share\kicad\template"
    ```

    **Linux**:
    ```
    cd /usr/share/kicad/template
    sudo chmod 777 ./
    ```

2. Clone the repository

    ```
    git clone git@github.com:nguyen-v/KDT_Hierarchical_KiBot.git
    ```

3. Install the fonts inside of [`kibot_resources/fonts`](kibot_resources/fonts) if not already installed on the system.

4. A custom color theme ([`Altium_Theme.json`](kibot_resources/colors/Altium_Theme.json)) is also provided in [`kibot_resources/colors`](kibot_resources/colors).
You should move this file to your KiCad Themes folder.

    **Windows**:

    `C:\Users\<USER_NAME>\AppData\Roaming\kicad\8.0\colors`

    **Linux**:

    `~/.config/kicad/8.0/colors`

1. Create a new project with:

    **File → New Project From Template** and select `KDT_Hierarchical_KiBot`

2. Create a new `dev` branch. This will be the working branch. 
   
   ```
   git checkout -b dev
   ```
   
3. Modify the following fields in [`kibot_main.yaml`](kibot_yaml/kibot_main.yaml#L528) according to your project:
    ```
      # Metadata ===================================================================

      PROJECT_NAME: Project Name
      BOARD_NAME: Board Name

      COMPANY: Company Name
      DESIGNER: Author

      LOGO: 'Logos/dummy_logo.png'
      GIT_URL: 'https://github.com/nguyen-v/KDT_Hierarchical_KiBot'

      # Preflight ==================================================================

      CHECK_ZONE_FILLS: false
      STACKUP_TABLE_NOTE: external layer thicknesses are specified after plating

      # BoM ========================================================================

      MPN_FIELD: 'Manufacturer Part Number'
      MAN_FIELD: 'Manufacturer'

      # Drill table and drill map parameters =======================================

      GROUP_ROUND_SLOTS: true  # whether or not to group round holes and slots
      GROUP_PTH_NPTH: 'no'  # for drill tables (CSV, PCB Print)
      GROUP_PTH_NPTH_DRL: false  # for .drl files

      # Gerber parameters ==========================================================

      PLOT_REFS: true # reference designators

      # Schematic parameters =======================================================

      COLOR_THEME: Altium_Theme
      SHEET_WKS: ${KIPRJMOD}/Templates/KDT_Template_PCB_GIT_A4.kicad_wks
      FAB_SCALING: 1
      ASSEMBLY_SCALING: 1

      # References to exclude from testpoint highlighting ==========================
      
      EXCLUDE_REFS: '[MB*]' # for components on the PCB but not on the schematic

      # 3D Viewer rotations (in steps) =============================================

      3D_VIEWER_ROT_X: 2
      3D_VIEWER_ROT_Y: -1
      3D_VIEWER_ROT_Z: 1
      3D_VIEWER_ZOOM: -1
      KEY_COLOR: '#00FF00' # background color to remove
    ```

4. The files inside of [`kibot_resources/templates`](kibot_resources/templates) should also be modified according to your project. These include Assembly and Fabrication notes, Impedance table and README file templates.

5. Edit the [`*.kicad_dru`](KDT_Hierarchical_KiBot.kicad_dru) if necessary according to your design rules. Right now, it has been set for PCBWay 6-layer PCBs with 2oz outer 1oz inner, focusing on lowest cost.

6. Edit the [`kibot_out_csv_bom.yaml`](kibot_yaml/kibot_out_csv_bom.yaml), [`kibot_out_html_bom.yaml`](kibot_yaml/kibot_out_html_bom.yaml) and [`kibot_out_xlsx_bom.yaml`](kibot_yaml/kibot_out_xlsx_bom.yaml) files according to the component fields that you use. You can refer to the [KiCost Documentation](https://hildogjr.github.io/KiCost/docs/_build/singlehtml/index.html) for the field names.