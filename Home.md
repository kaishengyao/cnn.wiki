# Welcome to the CNN wiki!

## Builds
### How to build double precision
CNN by default use single (float) precision. To build a double precision, uncomment the following macro in cnn/macros.h

    //    #define USE_DOUBLE

After this, recompile your code. 

## How to build data-parallel training
The following explains data-parallel training setup in the context of encoder/decoder. 

First, need to tell encoder/decoder that they will work on multiple sentences instead of one, which is the default. 

         Encoder.new_graph(cg);
         Encoder.set_data_in_parallel(C);
         Decoder.new_graph(cg);
         Decoder.set_data_in_parallel(C);

C is the number of sentences to be processed in parallel. 

The input data to encoder is organized in {T,C,H,W} layout, following cuDNN terminology. The right most is the fastest dimension. By default, CNN uses W = 1. C is the number of sentences. T is the length of the sentences. 
In the case of C=3, the data looks like [x0 y0 z0 x1 y1 z1 x2y2 z2…], where x,y,z denote sentences. 0,1,2 denote their time/frame instance. 

If encoder/decoder is RNNs, we unroll the data to have T-size vector of Expression. 

         Vector<Expression> source(slen);

Then feed the data to the encoder
 
   for (int t = 0; t < slen; ++t) {
        src_fwd[t] = Encoder.add_input(source[t]);
    }

Then extract the last state of encoder. 
    
    Vector<Expression> encoder_representation = Encoder.final_h();

This encoder_representation is an Expression with HxC dimension. 

Then initialize decoder

     Decoder.start_new_sequence(encoder_representation)

Then, do decoding

         for (int t = 0; t < oslen; ++t) {
             vector<int> vobs;
             for (auto p : osent)
             {
                 if (t < p.size())
                     vobs.push_back(p[t]);
                 else
                     vobs.push_back(-1);
             }
             Expression i_y_t = Decoder.add_input(vobs);
         }

## Profiling
### How to generate pdb file for release build
First need to setup in Visual Studio as follows. Then, build with release mode. The pdb file is in the same directory as exe. When doing profiling, use Analyze->Profile->Attach. 

    Linker->Debugging->Generate Debug Info = Yes (/DEBUG)
    Linker->Optimization->Reference = Yes (/OPT:REF)



## versions
v0.5 : naacl 2016 submission uses this version. 
