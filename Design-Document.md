## Resume XML Format
### Example

```
<Resume>
   <Address>1600 Pennsylvania Ave</Address>
   <Phone>510-999-9999</Phone>
   <Email>meat@spam.com</Email>

   <!-- Every top-level tag under Body is treated as a section header -->
   <Body>
      <Objective>To drink martinis, play volleyball, and work on my tan</Objective>
      <Education>
          <School Name="Didn't Study" Years="2013-2018" GPA="2.01">
              <Item>5x Academic Probation</Item>
              <Item>Gained ability to operate large motor vehicles without needing full consciousness</Item>
          </School>
      </Education>
   </Body>
</Resume>
```


## Template XML Format

```
<Template>
    <Resume>
        <html>
        <head>
            <title>My Example</title>
            <link rel="stylesheet" href="styles.css">
        </head>
        <body>
            <header>
               <p id="Details">{{Address}} {{Phone}}</p>
            </header>
            <section>
                <h2>Education</h2>
                {{Education.Children}} <!-- Will print out schools and details -->
            </section>
        </body>
        </html>
    </Resume>
</Template>
```
