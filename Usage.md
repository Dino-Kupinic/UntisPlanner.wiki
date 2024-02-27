# Usage
UntisPlanner is designed to be accessible and easy to use. Below is every feature explained.

## Navigation

The navbar contains the logo, settings and info button. Clicking on the logo brings you to the home page. From here you can also toggle between light and dark mode.
The info button contains general information like versions and time of build. The navbar is also responsive and turns into a burger menu on phone screens.

The related source file is located in `components/nav/NavBar.vue`.

## Settings

Here you can add/remove teachers and holidays. It is also possible to choose a language or change the primary theme color.
Currently as of `v0.6.0` the teachers and holidays are stored and persisted at the client. While there are no concrete plans on adding a database, there is discussion of working on an import/export feature to quickly add teachers and holidays.

The related source file is located in `pages/settings.vue`.

## Generation Settings

Here is where you will configure the output of the generation. Currently as of `v0.6.0` you can select a **federal state**, **period**, **year**, **teachers** and **lesson days**. This section also contains a button where you can reset your current configuration.
Below is a legend where each holiday is shown with their respective color.

> Please note that you need at least **2 teachers** to generate in the calendar.

The related source file is located in `components/generation_settings/GeneratorSettings.vue`.

## Calendar

For this project we use https://vcalendar.io/ (VCalendar).

### 1. How to navigate the calendar?
You can use the arrows in the top right/left to navigate a page. The minimum page is the current year. The maximum page is a few years into the future.

### 2. What am I seeing here?
You can see up to 12 months and all austrian holidays are marked in color with their respective periods. 
Clicking on a month opens up a little menu where you can travel the calendar more quickly.

### 3. I am having performance issues! Why?
While we can't pinpoint the issue exactly, there are a lot of checks going and lots of object being pushed into the attributes array, which contains all special markings in the calendar. Due to some kind of rendering issue, we use `:key` on the VCalendar component to let vue rerender it everytime the attributes array changes.

### 4. I want to add some of my own events! How do I do that?
Currently we only support custom holidays in the settings page, though even if they are not actual holidays, you can still give them whatever name you like.

The related source file is located in `components/calendar/Calendar.vue`.

## Export Table

After clicking on the generate button a table is generated with each teachers interruption times.

* From: Starts on the first monday where he does not have a lesson, regardless if he usually has lessons on thursday for example.
* To: Ends on the sunday of the week before he teaches again.

If you are happy with the result, you can proceed to the export button.

The related source file is located in `components/export_table/ExportTable.vue`.

## Export

Here you can choose whether you want a JSON or CSV file, you may also choose to copy the data to the clipboard. Currently as of `v0.6.0` you need to add a new `case:` to add you own preferred output format, eg. SQL. It is planned to make an easy to use interface for adding custom output formats.

The related source file is located in `components/export_table/ExportTableButton.vue`


