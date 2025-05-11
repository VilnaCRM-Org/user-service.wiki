Currently, there is a powerful tool installed at the project, created for automatically redesigning the code according to modern php standarts, appropriate versions, with needed edge. To understand, what is going on, it is recommended to get acquainted with the doc before. Here is the link: https://getrector.com/
The overall process lays in config file in root project directory: rector.php. It is the main file, around whom the whole rector's refactoring process is going around. So, make sure, before you started, that you have already configured your rector.php. Better to create rector.php by itself ih the root directory, configure it according to your needs and doc, and run commands.
The whole process looks like:
1. install rector:
`composer require rector/rector --dev`
2. run it 
`vendor/bin/rector`
3. You can get an error, but happy path will output you the following: 
`vendor/bin/rector`

 `No "rector.php" config found. Should we generate it for you? [yes]:`
 `> yes`


 `[OK] The config is added now. Re-run command to make Rector do the work!`
4. Specify config file
`<?php`

`use Rector\Config\RectorConfig;`
`use Rector\Set\ValueObject\SetList;`

`return RectorConfig::configure()`
    `->withPaths([`
        `__DIR__ . '/src',`
        `__DIR__ . '/tests',`
    `])`
    `->withPreparedSets(deadCode: true);`
As you can see there is a single object returning of RectorConfig type and the result of configure() method and chain which contains your exact settings.
This is an example of how it can be done. Generally, it is recommended to use already prepared sets, and composer based method with specified options of commonly used technologies, which contains already predefined rules. 
5. Run rector
After all work had been done, you can simply run rector with the following line:
`vendor/bin/rector process`
It will refactor your code in specified directories according to the rules you mentioned in config file.
6.(optional) Show possible changes
There is a variety of possible options you can attach to your rector process, one of them is next:
`vendor/bin/rector process --dry-run`
--dry-run tells us not to apply changes, but to output them. There is also different possible --output-format options, such as json,github,gitlab, etc.
Generally, you will see the progress bar, which can be also disabled by --no-progress-bar.
---
The whole number of rules you can find on official web-site https://getrector.com/find-rule.

`  -n, --dry-run                      Only see the diff of changes, do not save them to files.`
  `-a, --autoload-file=AUTOLOAD-FILE  Path to file with extra autoload (will be included)`
      `--no-progress-bar              Hide progress bar. Useful e.g. for nicer CI output.`
      `--no-diffs                     Hide diffs of changed files. Useful e.g. for nicer CI output.`
      `--output-format=OUTPUT-FORMAT  Select output format [default: "console"]`
      `--only=ONLY                    Fully qualified rule class name`
      `--only-suffix=ONLY-SUFFIX      Filter only files with specific suffix in name, e.g. "Controller"`
      `--debug                        Enable debug verbosity (-vvv)`
      `--memory-limit=MEMORY-LIMIT    Memory limit for process`
      `--clear-cache                  Clear cache`
      `--port=PORT                    `
      `--identifier=IDENTIFIER        `
      `--xdebug                       Allow running xdebug`
  `-h, --help                         Display help for the given command. When no command is given display help for the process command`
  `-V, --version                      Display this application version`
      `--ansi|--no-ansi               Force (or disable --no-ansi) ANSI output`
  `-c, --config=CONFIG                Path to config file [default: "/home/r00t/Desktop/php_template/php-service-template/rector.php"]`
  `-v|vv|vvv, --verbose               Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug`
