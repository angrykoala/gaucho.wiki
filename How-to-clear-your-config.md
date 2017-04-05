> for Gaucho 0.1.3

Gaucho automatically generates the files `config.json` and `tasks.json` (located in `<your-gaucho-folder>/resources/app`) if there are no present files with the default values. To clear your configuration:

1. Close any Gaucho instance
2. Remove `tasks.json` and/or `config.json`
3. Start Gaucho

Keep in mind that these files are uploading in real time by any running Gaucho instance and **should not** be modified while Gaucho is running.