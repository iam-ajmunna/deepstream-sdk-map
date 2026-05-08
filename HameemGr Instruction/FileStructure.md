ha_meem_ai_surveillance/
├── apps/                  # existing python apps
├── core/                  # existing core modules
├── deepstream-sdk-map/    # 🆕 NEW: DeepStream Integration Folder
│   ├── configs/
│   │   ├── ha_meem_master_config.txt       
│   │   ├── config_infer_primary.txt        
│   │   ├── config_infer_secondary.txt      
│   │   ├── labels_primary.txt              # <--- ADDED: YOLO Classes
│   │   └── labels_secondary.txt            # <--- ADDED: Face Recognition IDs
│   ├── models/            
│   │   └── (Symlink or copy of your .onnx files from root /models)
│   ├── scripts/
│   │   └── ds_whatsapp_bridge.py           
│   └── instruction-to-deepstream.md        
├── models/                
└── requirements.txt