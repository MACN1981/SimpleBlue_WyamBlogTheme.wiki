Most of the theme colors are controlled using CSS variables, located just at the start of the `styles.css`:

```CSS
/*
=======================================================================
Variables
=======================================================================
*/
body {
  --maincolor:rgb(57, 126, 182);
  --secondarycolor:#5b97c9;
  --tertiarycolor:rgb(130, 175, 213);
  --white:#ffffff;
  --background:#ffffff;
  --secondarybackground:#d1e8fc;
  --coloredbackground:rgba(209, 232, 252,0.5);
  --fontcolor:#000000;
  --secondaryfontcolor:#ffffff; 
  --linkcolor:#005aa3;  
  --secondarylinkcolor:#0087f5;
  --tablealt:rgba(209, 232, 252,0.5);
  --inactivetab:#d1e8fc;
}

/* dark mode*/
body.dark {
  --background:#000000;
  --secondarybackground:#8097aa;
  --fontcolor:#ffffff;
  --secondaryfontcolor:#000000;
  --linkcolor:#76bffa;
  --secondarylinkcolor:#d1e8fc;
  --inactivetab:#555555;
}

```
Those located in `body.dark` are used in the **Dark Mode** functionality and replace the default colors
