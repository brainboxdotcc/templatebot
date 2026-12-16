# D++ CMake Template (templatebot)

CMake template for a simple [D++](https://dpp.dev) bot. This template assumes that D++ is already installed.

## Compilation

    mkdir build
    cd build
    cmake ..
    make -j

If DPP is installed in a different location you can specify the root directory to look in while running cmake 

    cmake .. -DDPP_ROOT_DIR=<your-path>

If you're using **Haiku** you can specificy the root directory to be the non-packaged directory. (This assumes you installed D++ manually without the use of HPKGs)

    cmake .. -DDPP_ROOT_DIR="$(finddir B_SYSTEM_NONPACKAGED_DIRECTORY)"

## Running the template bot

Create a config.json in the directory above the build directory:

```json
{ "token": "your bot token here" }
```

Start the bot:

    cd build
    ./templatebot

## Extending the bot

You can add as many header files and .cpp files into the src and include folders as you wish. All .cpp files in the src directory will be linked together into the bot's executable.

## Renaming the bot

To rename the bot, search and replace "templatebot" in the `CMakeLists.txt` with your new bots name and then rename the templatebot folder in include. Rerun `cmake ..` from the `build` directory and rebuild.
