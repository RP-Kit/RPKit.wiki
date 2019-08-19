&raquo; [[Home]] &raquo; [[Development]] &raquo; Workspace setup

First clone the git repository:

```bash
git clone https://github.com/RP-Kit/RPKit.git
```

This should create a folder called RPKit that contains all modules.

Then import the build.gradle into IntelliJ/your IDE of choice. It should automatically find all of the other modules.

Running ```./gradlew clean build``` produces builds in the build/libs directory for each plugin. These can then be collected using one of the following scripts:

copy-plugins.sh (Used for copying plugins to a server)

Args:

* -v [version]: Copies a particular version of RPKit
* -w true: Uses worldedit selection instead of normal selection if set
* -p [professions/crafting-skill/none]: Sets which professions implementation to use
* -c [code dir]: Sets base directory for RPKit code
* -s [server dir]: Sets base directory for the server
```bash
USE_WORLDEDIT=false
PROFESSIONS="professions"
CODE_DIR="/home/`whoami`/Documents/rpkit"
SERVER_DIR="/home/`whoami`/Documents/minecraft/servers/rpkit-test"
while getopts :v:w:p:c:s opt; do
    case $opt in
        v)
            RPK_VERSION=$OPTARG
            ;;
        w)
            USE_WORLDEDIT=true
            ;;
        p)
            PROFESSIONS=$OPTARG
            ;;
        c)
            CODE_DIR=$OPTARG
            ;;
        s)
            SERVER_DIR=$OPTARG
            ;;
    esac
done
if [ -z $RPK_VERSION ]; then
    RPK_VERSION="1.8.0-SNAPSHOT"
fi
echo Copying RPKit version $RPK_VERSION to test server
cp "$CODE_DIR/bukkit/rpk-auction-lib-bukkit/build/libs/rpk-auction-lib-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-auction-lib-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-auctions-bukkit/build/libs/rpk-auctions-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-auctions-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-bank-lib-bukkit/build/libs/rpk-bank-lib-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-bank-lib-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-banks-bukkit/build/libs/rpk-banks-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-banks-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-character-lib-bukkit/build/libs/rpk-character-lib-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-character-lib-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-characters-bukkit/build/libs/rpk-characters-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-characters-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-chat-lib-bukkit/build/libs/rpk-chat-lib-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-chat-lib-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-chat-bukkit/build/libs/rpk-chat-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-chat-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-core-bukkit/build/libs/rpk-core-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-core-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-economy-bukkit/build/libs/rpk-economy-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-economy-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-economy-lib-bukkit/build/libs/rpk-economy-lib-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-economy-lib-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-permissions-lib-bukkit/build/libs/rpk-permissions-lib-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-permissions-lib-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-permissions-bukkit/build/libs/rpk-permissions-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-permissions-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-player-lib-bukkit/build/libs/rpk-player-lib-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-player-lib-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-players-bukkit/build/libs/rpk-players-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-players-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-shop-lib-bukkit/build/libs/rpk-shop-lib-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-shop-lib-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-shops-bukkit/build/libs/rpk-shops-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-shops-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-trade-bukkit/build/libs/rpk-trade-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-trade-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-stat-lib-bukkit/build/libs/rpk-stat-lib-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-stat-lib-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-stats-bukkit/build/libs/rpk-stats-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-stats-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-food-lib-bukkit/build/libs/rpk-food-lib-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-food-lib-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-food-bukkit/build/libs/rpk-food-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-food-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-payment-lib-bukkit/build/libs/rpk-payment-lib-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-payment-lib-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-payments-bukkit/build/libs/rpk-payments-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-payments-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-warp-lib-bukkit/build/libs/rpk-warp-lib-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-warp-lib-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-kit-lib-bukkit/build/libs/rpk-kit-lib-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-kit-lib-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-drink-lib-bukkit/build/libs/rpk-drink-lib-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-drink-lib-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-drinks-bukkit/build/libs/rpk-drinks-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-drinks-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-location-history-lib-bukkit/build/libs/rpk-location-history-lib-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-location-history-lib-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-tracking-lib-bukkit/build/libs/rpk-tracking-lib-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-tracking-lib-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-daily-quote-lib-bukkit/build/libs/rpk-daily-quote-lib-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-daily-quote-lib-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-essentials-bukkit/build/libs/rpk-essentials-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-essentials-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-lock-lib-bukkit/build/libs/rpk-lock-lib-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-lock-lib-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-locks-bukkit/build/libs/rpk-locks-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-locks-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-travel-bukkit/build/libs/rpk-travel-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-travel-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-feature-flag-lib-bukkit/build/libs/rpk-feature-flag-lib-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-feature-flag-lib-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-feature-flags-bukkit/build/libs/rpk-feature-flags-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-feature-flags-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-rolling-bukkit/build/libs/rpk-rolling-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-rolling-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-experience-lib-bukkit/build/libs/rpk-experience-lib-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-experience-lib-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-experience-bukkit/build/libs/rpk-experience-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-experience-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-skill-lib-bukkit/build/libs/rpk-skill-lib-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-skill-lib-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-skills-bukkit/build/libs/rpk-skills-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-skills-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-class-lib-bukkit/build/libs/rpk-class-lib-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-class-lib-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-classes-bukkit/build/libs/rpk-classes-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-classes-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-block-log-lib-bukkit/build/libs/rpk-block-log-lib-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-block-log-lib-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-block-logging-bukkit/build/libs/rpk-block-logging-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-block-logging-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-unconsciousness-lib-bukkit/build/libs/rpk-unconsciousness-lib-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-unconsciousness-lib-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-unconsciousness-bukkit/build/libs/rpk-unconsciousness-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-unconsciousness-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-moderation-lib-bukkit/build/libs/rpk-moderation-lib-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-moderation-lib-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-moderation-bukkit/build/libs/rpk-moderation-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-moderation-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-selection-lib-bukkit/build/libs/rpk-selection-lib-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-selection-lib-bukkit.jar"

if [ $USE_WORLDEDIT = true ]; then
    echo "Using WorldEdit"
    rm -f "$SERVER_DIR/plugins/rpk-selection-bukkit.jar"
    wget "https://dev.bukkit.org/projects/worldedit/files/2760373/download" -O "$SERVER_DIR/plugins/worldedit.jar"
    cp "$CODE_DIR/bukkit/rpk-selection-worldedit-bukkit/build/libs/rpk-selection-worldedit-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-selection-worldedit-bukkit.jar"
else
    echo "Not using WorldEdit"
    rm -f "$SERVER_DIR/plugins/rpk-selection-worldedit-bukkit.jar"
    rm -f "$SERVER_DIR/plugins/worldedit.jar"
    cp "$CODE_DIR/bukkit/rpk-selection-bukkit/build/libs/rpk-selection-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-selection-bukkit.jar"
fi

cp "$CODE_DIR/bukkit/rpk-store-lib-bukkit/build/libs/rpk-store-lib-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-store-lib-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-stores-bukkit/build/libs/rpk-stores-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-stores-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-item-quality-lib-bukkit/build/libs/rpk-item-quality-lib-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-item-quality-lib-bukkit.jar"

cp "$CODE_DIR/bukkit/rpk-item-quality-bukkit/build/libs/rpk-item-quality-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-item-quality-bukkit.jar"

if [ $PROFESSIONS = "crafting-skill" ]; then
    echo "Using crafting-skill for professions"
    rm -f "$SERVER_DIR/plugins/rpk-professions-lib-bukkit.jar"
    rm -f "$SERVER_DIR/plugins/rpk-professions-bukkit.jar"
    cp "$CODE_DIR/bukkit/rpk-crafting-skill-lib-bukkit/build/libs/rpk-crafting-skill-lib-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-crafting-skill-lib-bukkit.jar"
    cp "$CODE_DIR/bukkit/rpk-crafting-skill-bukkit/build/libs/rpk-crafting-skill-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-crafting-skill-bukkit.jar"
elif [ $PROFESSIONS = "professions" ]; then
    echo "Using professions for professions"
    rm -f "$SERVER_DIR/plugins/rpk-crafting-skill-lib-bukkit.jar"
    rm -f "$SERVER_DIR/plugins/rpk-crafting-skill-bukkit.jar"
    cp "$CODE_DIR/bukkit/rpk-professions-lib-bukkit/build/libs/rpk-professions-lib-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-professions-lib-bukkit.jar"
    cp "$CODE_DIR/bukkit/rpk-professions-bukkit/build/libs/rpk-professions-bukkit-$RPK_VERSION.jar" "$SERVER_DIR/plugins/rpk-professions-bukkit.jar"
else
    echo "Not using professions"
    rm -f "$SERVER_DIR/plugins/rpk-professions-lib-bukkit.jar"
    rm -f "$SERVER_DIR/plugins/rpk-professions-bukkit.jar"
    rm -f "$SERVER_DIR/plugins/rpk-crafting-skill-lib-bukkit.jar"
    rm -f "$SERVER_DIR/plugins/rpk-crafting-skill-bukkit.jar"
fi
```

collect-plugins.sh (Used for collecting all jars for a release)

Args:

* -v [version]: Copies a particular version of RPKit
* -c [code dir]: Sets base directory for RPKit code
* -o [output dir]: Sets directory to output plugins to

```bash
CODE_DIR="/home/`whoami`/Documents/rpkit"
while getopts :v:c:o opt; do
    case $opt in
        v)
            RPK_VERSION=$OPTARG
            ;;
        c)
            CODE_DIR=$OPTARG
            ;;
        o)
            OUTPUT_DIR=$OPTARG
    esac
done
if [ -z $RPK_VERSION ]; then
    RPK_VERSION="1.8.0-SNAPSHOT"
fi
if [ -z $OUTPUT_DIR ]; then
    OUTPUT_DIR="/home/`whoami`/Documents/rpkit-$RPK_VERSION"
fi
echo Collecting plugins for RPKit $RPK_VERSION in $OUTPUT_DIR

mkdir "$OUTPUT_DIR"

cp "$CODE_DIR/bukkit/rpk-auction-lib-bukkit/build/libs/rpk-auction-lib-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-auction-lib-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-auctions-bukkit/build/libs/rpk-auctions-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-auctions-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-bank-lib-bukkit/build/libs/rpk-bank-lib-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-bank-lib-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-banks-bukkit/build/libs/rpk-banks-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-banks-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-character-lib-bukkit/build/libs/rpk-character-lib-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-character-lib-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-characters-bukkit/build/libs/rpk-characters-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-characters-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-chat-lib-bukkit/build/libs/rpk-chat-lib-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-chat-lib-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-chat-bukkit/build/libs/rpk-chat-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-chat-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-core-bukkit/build/libs/rpk-core-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-core-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-economy-bukkit/build/libs/rpk-economy-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-economy-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-economy-lib-bukkit/build/libs/rpk-economy-lib-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-economy-lib-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-permissions-lib-bukkit/build/libs/rpk-permissions-lib-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-permissions-lib-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-permissions-bukkit/build/libs/rpk-permissions-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-permissions-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-player-lib-bukkit/build/libs/rpk-player-lib-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-player-lib-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-players-bukkit/build/libs/rpk-players-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-players-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-shop-lib-bukkit/build/libs/rpk-shop-lib-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-shop-lib-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-shops-bukkit/build/libs/rpk-shops-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-shops-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-trade-bukkit/build/libs/rpk-trade-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-trade-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-stat-lib-bukkit/build/libs/rpk-stat-lib-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-stat-lib-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-stats-bukkit/build/libs/rpk-stats-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-stats-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-food-lib-bukkit/build/libs/rpk-food-lib-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-food-lib-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-food-bukkit/build/libs/rpk-food-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-food-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-payment-lib-bukkit/build/libs/rpk-payment-lib-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-payment-lib-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-payments-bukkit/build/libs/rpk-payments-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-payments-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-warp-lib-bukkit/build/libs/rpk-warp-lib-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-warp-lib-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-kit-lib-bukkit/build/libs/rpk-kit-lib-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-kit-lib-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-drink-lib-bukkit/build/libs/rpk-drink-lib-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-drink-lib-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-drinks-bukkit/build/libs/rpk-drinks-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-drinks-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-location-history-lib-bukkit/build/libs/rpk-location-history-lib-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-location-history-lib-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-tracking-lib-bukkit/build/libs/rpk-tracking-lib-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-tracking-lib-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-daily-quote-lib-bukkit/build/libs/rpk-daily-quote-lib-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-daily-quote-lib-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-essentials-bukkit/build/libs/rpk-essentials-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-essentials-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-lock-lib-bukkit/build/libs/rpk-lock-lib-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-lock-lib-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-locks-bukkit/build/libs/rpk-locks-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-locks-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-travel-bukkit/build/libs/rpk-travel-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-travel-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-feature-flag-lib-bukkit/build/libs/rpk-feature-flag-lib-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-feature-flag-lib-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-feature-flags-bukkit/build/libs/rpk-feature-flags-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-feature-flags-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-rolling-bukkit/build/libs/rpk-rolling-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-rolling-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-experience-lib-bukkit/build/libs/rpk-experience-lib-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-experience-lib-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-experience-bukkit/build/libs/rpk-experience-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-experience-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-skill-lib-bukkit/build/libs/rpk-skill-lib-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-skill-lib-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-skills-bukkit/build/libs/rpk-skills-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-skills-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-class-lib-bukkit/build/libs/rpk-class-lib-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-class-lib-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-classes-bukkit/build/libs/rpk-classes-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-classes-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-block-log-lib-bukkit/build/libs/rpk-block-log-lib-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-block-log-lib-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-block-logging-bukkit/build/libs/rpk-block-logging-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-block-logging-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-unconsciousness-lib-bukkit/build/libs/rpk-unconsciousness-lib-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-unconsciousness-lib-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-unconsciousness-bukkit/build/libs/rpk-unconsciousness-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-unconsciousness-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-moderation-lib-bukkit/build/libs/rpk-moderation-lib-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-moderation-lib-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-moderation-bukkit/build/libs/rpk-moderation-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-moderation-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-selection-lib-bukkit/build/libs/rpk-selection-lib-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-selection-lib-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-selection-worldedit-bukkit/build/libs/rpk-selection-worldedit-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-selection-worldedit-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-selection-bukkit/build/libs/rpk-selection-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-selection-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-store-lib-bukkit/build/libs/rpk-store-lib-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-store-lib-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-stores-bukkit/build/libs/rpk-stores-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-stores-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-item-quality-lib-bukkit/build/libs/rpk-item-quality-lib-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-item-quality-lib-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-item-quality-bukkit/build/libs/rpk-item-quality-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-item-quality-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-crafting-skill-lib-bukkit/build/libs/rpk-crafting-skill-lib-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-crafting-skill-lib-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-crafting-skill-bukkit/build/libs/rpk-crafting-skill-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-crafting-skill-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-professions-lib-bukkit/build/libs/rpk-professions-lib-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-professions-lib-bukkit-$RPK_VERSION.jar"

cp "$CODE_DIR/bukkit/rpk-professions-bukkit/build/libs/rpk-professions-bukkit-$RPK_VERSION.jar" "$OUTPUT_DIR/rpk-professions-bukkit-$RPK_VERSION.jar"
```