# Comcar Tools plugin for WordPress

With a Carmen Data vehicle data subscription, you can use our WordPress plugins to easily add our tools to your site.

## What does it do?

This plugin includes the following tools:

### Company Car/Van Tax calculators

The Tax Calculator tool allows users to calculate how much company car or van tax they will incur.

### MPG Calculator

This tool calculates miles per gallon and litres per 100km based on distance travelled and fuel used.

### CO2 Footprint Calculator

The Footprint Calculator tool is a simple way to allow users to calculate their CO2 tailpipe emissions based on fuel used, cost of fuel or distance travelled.

## Installation

### Prerequisites

The following are required in order to use the Comcar Wordpress Plugins:

#### Old versions

If you are using the V1 plugin, you'll need to remove that first, via the "Plugins" sectionn in `wp-admin`, "deactivate" then "delete" the old plugin.

#### Data subscription with Carmen Data Ltd

You'll need to get in touch with [Carmen Data Ltd](http://carmendata.co.uk) in order to set up a subscription for the Car and Van data you require. This is kept up to date with manufacturers official data as it is released, and will be immediately available in the plugins.

The subscription will give you the credentials required to access the core functionality of the Wordpress plugins.

#### SoapClient module installed in PHP: http://php.net/manual/en/class.soapclient.php

The SoapClient is required to decode the information sent from the Comcar webservices that the Wordpress plugin makes use of.

Some resources for installing SoapClient:

- [CentOS - yum install](http://stackoverflow.com/a/35939436/884842)
- [CentOS - yum install](http://serverfault.com/a/419039/65594)
- [Windows - diagnose and enable](http://stackoverflow.com/a/11391550/884842)
- [Windows - enable in PHP.ini](http://stackoverflow.com/a/22397686/884842)
- [PHP Documentation](http://php.net/manual/en/soap.installation.php)

### Steps

Download the `.zip` of the latest release: https://github.com/carmendata/comcar-wordpress-plugin-v2/releases

From your WordPress installation's admin area (`/wp-admin`) find the "Plugins" section and click the "Add New" button

![image](https://user-images.githubusercontent.com/1201871/168547929-5885890e-e117-48c0-bf27-8355023f7bb0.png)

On the "Add plugins" page, click the "Upload Plugin" button, then "Choose file" and in the popup window navigate to the `.zip` file downloaded in the earlier step and select it. Once the popup closes, the "Install Now" button will be activated and you can press that.

![image](https://user-images.githubusercontent.com/1201871/168548496-4347e5b6-8a3b-45cc-81e6-ed1799cddd5e.png)

**If you have any errors at this step, your WordPress admin user may not have permissions to upload the plugin via the `/wp-admin` area. You'll need to contact your website administrator and get them to upload and unzip the plugin to your plugins folder**

Once the plugin has been uploaded, you can click "Activate Plugin"

![image](https://user-images.githubusercontent.com/1201871/168549380-87de2dfd-83cb-4419-93ea-1ad51454561b.png)

After clicking that, you should be redirected back to the plugins page listing "Comcar Tools" and also showing the "Comcar tools settings" menu item in the left hand side bar. Click that to view the plugin settings.

![image](https://user-images.githubusercontent.com/1201871/168549504-c3448e1d-1351-45b6-8691-72c36ea12d8e.png)

In the "Main Settings" tab, you need to enter you Car Channel ID and Pubhash for the Car Tax Calcutor, MPG Calculator and CO2 Footprint Calculator.
For the Van Tax Calculator you'll need a Van Channel ID and Pubhash. These are obtained from Carmen Data Ltd as part of your vehicle data subscription.

![image](https://user-images.githubusercontent.com/1201871/168549899-027afc5f-d8aa-45db-93e0-3e218e8060dd.png)

In the "Pages" tab, you need to select the WordPress Page that you would like the tool to appear on. The pages are made in the WordPress admin area and are not part of the plugin.

![image](https://user-images.githubusercontent.com/1201871/168550422-3263143a-1377-4fef-968b-d38d03dfe0f6.png)

When creating your WordPress Page any content you add will appear before the tool, allowing you to add custom content before the tools

Car Tax Calcuator with custom content:

![image](https://user-images.githubusercontent.com/1201871/168550905-253584a3-c3b3-4cc6-9e79-e406725e8e9b.png)

Van Tax Calculator with no custom content:

![image](https://user-images.githubusercontent.com/1201871/168550952-d77cad5e-f435-49c6-9eec-1c061c632dfd.png)

You can customise the columns on the 2nd stage of the Car/Van Tax Calculator, using the "Company Car Tax" and "Company Van Tax" settings pages in the plugin settings.

Tick the columns that you want to show in the order you want to see them, and override their labels with the text boxes. This will update the "Model Page column list/headings" values lower down the page, which are reflected on the model page of the plugin

![image](https://user-images.githubusercontent.com/1201871/168551545-51ca8f38-ce60-4e8c-8188-93dfff5757bf.png)
