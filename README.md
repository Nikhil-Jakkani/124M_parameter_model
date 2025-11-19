# Building a 124M LLM from Scratch 🚀

Learn to build and train a language model (same size as GPT-2 Small) on a free GPU.

## 🎯 SPECIFICATIONS

- **124M parameter transformer model** (GPT-2 Small size)
- Complete architecture: RoPE, Flash Attention, 12 transformer layers
- Full training pipeline on WikiText-2 dataset
- Text generation system
- **Total cost: $0** (runs on Google Colab free tier)

## 📊 Results

After training (~1.5-2 hours), your model will:

✅ Generate grammatically correct English  
✅ Show it learned language patterns  
✅ Demonstrate proper sentence structure  

## 📖 Structure
```
Part 1: Architecture (2-3 hours)
├── Model configuration
├── Rotary positional embeddings (RoPE)
├── Flash attention mechanism
├── Transformer blocks
└── Complete model assembly

Part 2: Training (3-4 hours)
├── WikiText-2 dataset loading
├── Tokenization (GPT-2 tokenizer)
├── Training loop implementation
├── Loss optimization
└── Checkpoint management

Part 3: Generation
├── Text generation implementation
├── Sampling strategies
└── Testing your trained model
```