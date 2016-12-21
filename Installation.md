## Installation Guide
1. Clone Evoke
2. Get the default config files
3. Humhub default installation
4. Enable Evoke Modules in order
5. Change Humhub design theme for Evoke

## 1. Clone Evoke
Type in your command line: 
`git clone git@github.com:EvokeNet/humhub.git folder_name`

## 2. Default Config Files
Create these files and add them to `humhub_folder/protected/config/`:

### 2.1 common.php
`<?php`

`return [`
`];`

### 2.2 console.php
`<?php`

`return [`
`];`

### 2.3 dynamic.php
`<?php`

`return [`
`];`

### 2.4 web.php
`<?php`

`return [`
	 `'modules' => [`
	    `'gii' => [`
	        `'class' => 'yii\gii\Module',`
	        `'allowedIPs' => ['127.0.0.1',  '::1', '192.168.1.*'],`
	    `],`
	`]`

`];`

## 3. Humhub Default Installation
- Access your humhub url
- You should see the Humhub installation wizard
- Choose your language and click on `Next`
- You should see the System Check view, correct the issues and click on `Check Again` until you're able to click on `Next`
- Configure your database (`TODO: Database Configuration guide`) and click on `Next`
- Name your Evoke and click on `Next`
- Configuration: Choose `Skip this step, I want to set up everything manually` and click on `Next`
- Set your admin account data and click on `Create Admin Account`
- Example Contents: Uncheck `Set up example content`
- Done! Sign in to continue the Evoke Installation

## 4. Modules Order
- Access Administration page, then click on `Modules`
- Enable one by one:
1. MultiLanguage
2. Matching
3. Powers
4. Graphic Novel
5. Coin
6. Teams
7. Achievements
8. Marketplace
9. Stats
10. Static Pages for Static Content
11. Prizes
12. Missions

## 5. Change Humhub Design Theme