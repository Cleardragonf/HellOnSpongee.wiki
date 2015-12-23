package me.Cleardragonf.ExplosionGuard;
 
import ninja.leaping.configurate.commented.CommentedConfigurationNode;
import ninja.leaping.configurate.loader.ConfigurationLoader;

import java.io.File;
import java.io.IOException;
 
public class ConfigurationManager {
 
        private static ConfigurationManager instance = new ConfigurationManager();
       
        public static ConfigurationManager getInstance() {
                return instance;
        }
       
        private ConfigurationLoader<CommentedConfigurationNode> configLoader;
        private CommentedConfigurationNode config;
      
        public void setup(File configFile, ConfigurationLoader<CommentedConfigurationNode> configLoader) {
                this.configLoader = configLoader;
               
                if (!configFile.exists()) {
                        try {
                                configFile.createNewFile();
                                loadConfig();
                                config.getNode("").setComment("").setValue("");
                                config.getNode("Notify", "Locate_Special_Ores").setValue("false");
                                config.getNode("Special_Messages", "Custom_Message_1_Enabled").setValue("false");
                                config.getNode("Sepcial_Messages", "Custom_Message_1_Message").setValue("this here is a Custom Message");
                                config.getNode("Special_Messages", "Custom_Message_2_Enabled").setValue("false");
                                config.getNode("Special_Messages", "Custom_Message_2_Message").setValue("This here is the 2nc Message");
                                config.getNode("Special_Messages", "Custom_Message_3_Enabled").setValue("false");
                                config.getNode("Special_Messages", "Custom_Message_3_Message").setValue("This here is the 3rd Message");
                                config.getNode("Teleportation", "Custom_Teleport_Block_1").setValue("SeaLamp");
                                saveConfig();
                        }
                       
                        catch (Exception e) {
                                e.printStackTrace();
                        }
                }
               
                else {
                        loadConfig();
                }
        }
       
        public CommentedConfigurationNode getConfig() {
                return config;
        }
       
        public void saveConfig() {
                try {
                        configLoader.save(config);
                }
               
                catch (IOException e) {
                        e.printStackTrace();
                }
        }
       
        public void loadConfig() {
                try {
                        config = configLoader.load();
                }
               
                catch (IOException e) {
                        e.printStackTrace();
                }
        }
}